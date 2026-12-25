---
title: "Kubernetes backups that survive ransomware"
classes: wide
series: one-person-kubernetes
date: 2026-12-23 12:00:00 +0100
---

_This post is part of a series on [securing Kubernetes when IT is one person]({% post_url
2026-12-23-securing-kubernetes-when-it-is-one-person %})._

Ultimately, most companies care more about their data than the specific Kubernetes nodes or workloads that comprise
their cluster. If push comes to shove, you want to have the option to obliterate your cluster and infrastructure without
permanently losing all your data. The best thing you can do to protect yourself against data _loss_ is backups, and it
doesn't matter whether the data was lost to ransomware or to a colleague making an oopsie in the wrong
`context`.[^theft]

I follow the 3-2-1 rule: three copies of the data, on two different kinds of storage, with one copy off-site.[^321]

By default my workloads use on-node storage (Longhorn) which is replicated to two nodes in the cluster. This is **not**
a backup! Replication protects you from a broken node, but if you delete or corrupt a file, that change is replicated
too. The deployments which I care most about therefore have a storage class which indicates that they should be
snapshotted and backed up to my secondary storage: a TrueNAS server, from which I also export workload-dedicated NFS
shares.

## Off-site backup using `rsync`

Every night, a `CronJob` in the cluster mounts the TrueNAS datasets read-only and copies them off-site. I use `rsync`
with `--backup` and `--backup-dir`, so that overwritten files are moved aside, rather than lost:

```sh
rsync -a --backup --backup-dir=../data-replaced/$(date +%F) /data/ backup@offsite:data/
```

Note the absence of `--delete`, meaning that if someone deletes everything on the TrueNAS, the off-site copy is
unaffected. The price is that the off-site copy keeps growing, but I have a job running on the off-site server which
alerts me if I'm at risk of running out of available space.

## Ransomware

The flags are not what protects you from ransomware, though. An attacker who gets hold of the SSH key (or compromises
the cluster) could simply craft another command altogether and execute arbitrary commands towards the off-site server.
What matters is what the off-site server _allows_. In my case, the key is bound to a _forced command_ in
`authorized_keys`:

```
restrict,command="/path/to/backup-gate" ssh-ed25519 AAAA...
```

Whatever the client asks for, the server runs `backup-gate`: a small script which refuses everything but the expected
`rsync` command. It also creates a new backup directory for every transfer, regardless of which one the client asked
for. Whoever steals the key can overwrite _the current copy_, but not the old versions, which the server keeps for 90
days.

I also have two alerts set up. The first one notifies me if a dataset on the TrueNAS suddenly grows a lot within an
hour. Because the datasets are snapshotted, ransomware which encrypts all files in place looks like a lot of new data.
The second one notifies me if an unusual number of files are moved to the backup directory during the nightly sync. That
one can be up to a day late, but it tells me which night to restore from. Together with `backup-gate`, I see these as a
very simple, yet effective, ransomware protection.

## Data that's not regular data

Two things that are easy to forget:

- **Databases:** A snapshot of a running database is typically only _crash-consistent_, i.e., it looks as if someone
  pulled the plug. Most databases can recover from that, but I wouldn't bet my business on it. Use the database's own
  tooling to create a proper dump, and back that up as well.
- **Manifests and config:** To rebuild a cluster you also need its manifests (which are in Git, if you've [read my post
  on GitOps]({% post_url 2026-10-16-gitops %})), its secrets, and the keys used to encrypt your backups. If the only
  copy of a key lives in the cluster you're trying to restore, you don't have a backup.

## Test your backups

I urge you to have two backup tests: one automated, which runs every night and verifies the integrity of your off-site
data; and one manual, which you run at some appropriate interval as part of your _disaster recovery simulation_. (I
know, I know, that sounds like an awful lot of work, but if you don't test your backups you're potentially throwing time
and money away.) The automated test should alert you when it fails, but also when it hasn't run at all.[^alerts]

Seriously. It's not enough to SSH into the storage solution and do an `ls`. You need to restore the data, start the
application that uses it, and check that it works as expected.

<!-- --------------------------------------------------------------------------------------------------------------- -->

<!-- FEET NOTES -->

[^theft]: Note though that backups do nothing against data _theft_. If someone threatens to publish your data, it
    doesn't help that you have another copy of it. (But more on that in posts to come.)

[^321]: And searching for "backups 321" online, I see that so does
    [Veeam](https://www.veeam.com/blog/321-backup-rule.html),
    [Backblaze](https://www.backblaze.com/blog/the-3-2-1-backup-strategy/) and
    [Cohesity](https://www.cohesity.com/glossary/321-backup-rule/); so I guess I'm in good company.

[^alerts]:  This is true for every alert you ever set up! If you're not validating your tests, a test which
            silently stops running looks an awful lot like a test that passes.

<!-- REFERENCES -->
