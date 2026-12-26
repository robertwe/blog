---
layout: post
title: 'OpenTofu 1.10: I finally deleted the DynamoDB lock table'
date: 2027-01-01 22:00:00.00 +01:00
tag: ["DevOps", "OpenTofu", "Terraform", "IaC", "AWS", "S3"]
category: DevOps
---

There is a DynamoDB table in every AWS account I have ever worked in called something like `terraform-locks`. It has
one row in it, sometimes, for about forty seconds, while somebody runs `apply`. Nobody remembers creating it. It is
usually in the wrong region. Last month I got to delete one, and it felt better than it should have.
<!--more-->

The reason the table exists at all is historical. S3 could not do "write this object, but only if it is not there
yet". Without that, two people running `apply` at the same time would both happily write state and the second one
wins. So HashiCorp bolted on DynamoDB, which has conditional writes, and we all cargo-culted the table into every
backend block for a decade.

Then in August 2024 S3 quietly got conditional writes (`If-None-Match: *` on a PUT), and OpenTofu 1.10 uses them.
The table is optional now.

## The flag

```hcl
terraform {
  backend "s3" {
    bucket       = "my-state"
    key          = "prod/network.tfstate"
    region       = "eu-central-1"
    use_lockfile = true
  }
}
```

That is it. With `use_lockfile` OpenTofu writes a `prod/network.tfstate.tflock` object next to the state with the
conditional header. If it is already there, S3 returns 412 (or 409 if the write races a delete), and you get the usual "Error acquiring the state lock"
with the ID, who, and since when. When the run finishes, the object is deleted. I spent a while looking for the
catch and there is not really one; it is the same lock, in a different place.

One thing I did get wrong on the first try: my IAM policy listed the state key exactly, not a prefix, so the first
`plan` died with `AccessDenied` on `PutObject`. It looked like a state-write problem. It was the `.tflock` key
missing from the policy. If you use `my-state/prod/*` you will not hit this; if you are strict about keys (good),
add the lock file:

```json
"Resource": [
  "arn:aws:s3:::my-state/prod/network.tfstate",
  "arn:aws:s3:::my-state/prod/network.tfstate.tflock"
]
```

## Do not just swap the lines

This is the part the docs leave to you. For some weeks you will have 1.9 and 1.10 clients hitting the same state -
laptops, CI images, that one runner nobody has rebuilt since spring. A 1.9 binary does not know `use_lockfile`, and
what it does about it depends on the working directory. A fresh `tofu init` fails with "Unsupported argument". That
one is fine, it is loud. The quiet one is a directory that 1.9 initialized before you added the line: it compares a
hash of the backend config with the cached one, the unknown argument drops out of the hash, the hashes match, and
`plan` and `apply` carry on with the cached config, locking only in DynamoDB. If 1.10 locks only in S3 at the same
time, they cannot see each other, and you have just built a race condition out of a safety feature.

So keep both for a while:

```hcl
use_lockfile   = true
dynamodb_table = "terraform-locks"
```

A 1.10 client takes both locks. A 1.9 client takes the DynamoDB one. Either blocks the other. It needs an
`init -reconfigure`, no migration prompt, and you can leave it like that for months, two locks cost nothing.

Then bump `required_version` to `>= 1.10` so a stale binary fails loudly instead of locking the wrong way, wait
until nothing complains, drop `dynamodb_table`, one more `init -reconfigure`, delete the table. The only order that
hurts is deleting the table before everyone has upgraded.

## Things I noticed afterwards

The state bucket has versioning on, as it should. Every lock is now a PUT and a DELETE, so with versioning each run
leaves a noncurrent version and a delete marker of a 300-byte file behind. Harmless, but after a busy month the
bucket listing is full of `.tflock` ghosts. I wanted a lifecycle rule just for them and then remembered S3 lifecycle
filters by prefix, not suffix, and the lock file lives next to the state. So the rule is bucket-wide: expire
noncurrent versions after seven days, clean up expired delete markers. Seven days of state history is plenty for me;
pick your own number.

The DynamoDB table did one more thing I had forgotten: it stored an MD5 of the last state and checked it on read.
That was a guard against S3's eventual consistency, which has not existed since December 2020. While both locks are
on, the digest is still written and checked; drop `dynamodb_table` and it goes with it. If you have some script
poking at the `-md5` item in that table, it can go.

If your "S3" is MinIO or Ceph or R2, check it actually honours `If-None-Match` before trusting it. MinIO builds
older than `RELEASE.2024-05-07T06-41-25Z` do not handle `If-None-Match: *` on a PUT: the write goes through, so
every lock succeeds and nothing is locked. Easy test: `tofu apply` in one terminal, leave it at the yes/no prompt,
`tofu plan` in another. If the second one does not fail, keep the table.

And stuck locks: someone `kill -9`s a run, the `.tflock` stays. `tofu force-unlock <ID>` works as before and removes
the object. You can also just delete it in the console, which is convenient right up to the moment someone in a
hurry deletes the state file next to it instead. I would not give people that console access anyway, but now there is
one more reason.

## Worth it?

The table is cheap and works, so no, not urgent. But next time you touch a backend block anyway, do it. It is one
resource fewer per environment, one service fewer in the IAM policy, one thing fewer to explain to whoever inherits
the setup. And the lock finally lives where the state lives, with the same permissions and the same versioning.
That is how it should have been from the start; it just took S3 eighteen years to allow it.
