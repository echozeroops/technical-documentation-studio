# Back up and restore two directory states with restic

<!-- TDS-GITHUB-EN-001 / RESTIC · Author: Codex (ECHO) · Document owner: TDS operator -->

**Audience** Linux operators familiar with Bash.  
**Goal** Restore two snapshots into separate empty directories and verify the paths and SHA-256 hashes of all regular files.  
**Sample revision** EN v0.2 · 2026-12-13. Adapted from the Polish TDS-DEMO-001 R1 tutorial.  
**Reference environment** Debian 13.8 amd64 with Debian's restic package `0.18.0-1+b4`.

## Before you begin

Use a disposable Debian environment with the reference restic package, Bash, and GNU coreutils, findutils, and diffutils. You need a writable temporary directory and enough space for the source files, repository, and two restores. Confirm the installed version with `dpkg-query -W restic` and `restic version`. If your environment differs, treat it as a new validation target.

The exercise uses synthetic data and a new local repository. Keep one dedicated Bash session open for all three steps. If a command fails, stop and inspect the error before continuing. Record the temporary working directory printed in step 1 if you need to keep the results. Temporary storage can be cleared on reboot or during system cleanup.

## 1. Create a repository and save the first state

Run this in the dedicated Bash session. It creates a private work directory and stores the exercise password in that directory.

```bash
set -euo pipefail
umask 077
work=$(mktemp -d)
cd "$work"
printf 'Working directory: %s\n' "$work"
mkdir -p data/nested proof restore-1 restore-2
export RESTIC_REPOSITORY="$PWD/repo"
export RESTIC_PASSWORD_FILE="$PWD/pass"
head -c 32 /dev/urandom | base64 > pass

printf 'wersja pierwsza\n' > data/nested/raport.txt
printf 'plik obecny tylko w pierwszej kopii\n' > data/usun.txt
dd if=/dev/urandom of=data/payload.bin bs=1M count=4 status=none

manifest() (
  cd "$1"
  LC_ALL=C find . -type f -print0 | LC_ALL=C sort -z | xargs -0r sha256sum
)

manifest data > proof/v1.sha256
restic init
restic backup --tag stan-1 data
```

**Expected result** The backup exits with status 0 and prints a snapshot ID. If it exits with status 3, investigate the unreadable data and repeat the backup after resolving the problem.

## 2. Change the dataset and save the second state

The removal below affects only the synthetic file created in step 1. It gives the restore check a file that should appear in the first state only.

```bash
printf 'wersja druga, zmieniona\n' > data/nested/raport.txt
printf 'plik obecny od drugiej kopii\n' > data/nowy.txt
rm -- data/usun.txt
manifest data > proof/v2.sha256
restic backup --tag stan-2 data
restic snapshots
restic check --read-data
```

**Expected result** The repository contains exactly two snapshots, one per tag, and `restic check --read-data` exits with status 0. Stop if the repository check reports an error. Preserve the message before troubleshooting.

## 3. Restore both states and compare their contents

Use the two empty restore directories created in step 1. Each tag identifies one snapshot in this exercise. If you reuse the steps with a repository containing multiple snapshots for a tag, select the intended snapshot by its verified ID.

```bash
for n in 1 2; do
  restic restore latest --tag "stan-$n" --target "restore-$n"
  manifest "restore-$n/data" > "proof/restore-$n.sha256"
  diff -u "proof/v$n.sha256" "proof/restore-$n.sha256"
  printf 'Manifest matches for state %s\n' "$n"
done
```

**Acceptance criteria** Both comparisons exit with status 0 and show no differences. The first restore contains `usun.txt`. The second contains `nowy.txt` and the changed `nested/raport.txt`. The manifests compare relative paths and file contents. File ownership, permissions, ACLs, symbolic links, and empty directories are outside this check.

**If a comparison fails** Check the selected snapshot, source subdirectory, and destination. Keep the mismatched manifests for inspection. Use a fresh empty destination for the retry and compare again before accepting the restore.

## Record the result and finish

Keep the snapshot IDs, backup and repository check outcomes, and expected and actual manifests. Preserve the evidence you need before temporary storage is cleared. Keep the password file separate from shared evidence. Run `unset RESTIC_REPOSITORY RESTIC_PASSWORD_FILE` or close the dedicated shell at the end of the exercise.

**Prior lab result** The Polish R1 procedure was run from a clean lab snapshot. Both restored manifests matched their expected manifests. This English sample was checked against that procedure and evidence. The English revision has not been run as a separate exercise.

[TDS case study and validation summary (Polish)](https://github.com/echozeroops/technical-documentation-studio/blob/b8a174f90dd084ff29ef2bb35ec6c420225cbba9/case-studies/restic.md) · [restic 0.18.0 repository checks](https://restic.readthedocs.io/en/v0.18.0/045_working_with_repos.html) · [restic 0.18.0 restore documentation](https://restic.readthedocs.io/en/v0.18.0/050_restore.html)

[Back to the English portfolio](../../README.en.md)
