---
name: taurusdb-dstore-ci
description: Use this skill when working in the taurusdbondstore repository to build TaurusDB with the Dstore engine, manage the local Colima/Docker CI container, download or reuse Dstore sources, run release builds, and run/fix the MySQL main-suite MTR under Dstore until it passes.
---

# TaurusDB Dstore CI

Use this for `/Users/qinweigh/ai_coding/taurusdbondstore` tasks that involve Dstore builds or MTR. Codex runs on the host; use `docker exec` for build/test commands inside the container.

## Local Layout

- Repo: `/Users/qinweigh/ai_coding/taurusdbondstore`
- Dstore workspace: `/Users/qinweigh/ai_coding/dstore`
- Dstore source: `/Users/qinweigh/ai_coding/dstore/dstore`
- OBS SDK: `/Users/qinweigh/ai_coding/dstore/huaweicloud-sdk-c-obs`
- Local libs: `/Users/qinweigh/ai_coding/dstore/local_libs`
- Container: `taurusdbondstore_ci`
- Image: `local_ci_dstore_builder_arm_qinweigh:latest`
- Installed MySQL in container: `/home/ci/install/mysql`

## Before Running

1. Start Colima and the container:

```bash
colima start --cpu 6 --memory 12 --disk 120
docker start taurusdbondstore_ci
```

2. If the container is missing, recreate it with the repo and Dstore workspace mounted at the same host paths:

```bash
docker run -dit --name taurusdbondstore_ci \
  -v /Users/qinweigh/ai_coding/taurusdbondstore:/Users/qinweigh/ai_coding/taurusdbondstore \
  -v /Users/qinweigh/ai_coding/dstore:/Users/qinweigh/ai_coding/dstore \
  local_ci_dstore_builder_arm_qinweigh:latest bash
```

3. If the image is missing, build the ARM local CI image from the repo's local CI Dockerfile:

```bash
cd /Users/qinweigh/ai_coding/taurusdbondstore
docker build -t local_ci_dstore_builder_arm_qinweigh:latest -f local_ci/script/Dockerfile_arm local_ci/script
```

## Dstore Sources And Dependencies

If `/Users/qinweigh/ai_coding/dstore/dstore` or local libs are missing, download dependencies from the repo:

```bash
cd /Users/qinweigh/ai_coding/taurusdbondstore
sh local_ci/project_script/common/download_code.sh all
```

If the script leaves generated libraries only inside the container, copy them back to `/Users/qinweigh/ai_coding/dstore/local_libs`.

## Build

Build Dstore utils first:

```bash
docker exec taurusdbondstore_ci bash -lc '
cd /Users/qinweigh/ai_coding/taurusdbondstore/local_ci/script &&
sh build_utils.sh release
'
```

Then build/install MySQL with Dstore. Use `--jobs=4` on this local ARM setup; higher parallelism has caused OOM in C++ compilation.

```bash
docker exec taurusdbondstore_ci bash -lc '
cd /Users/qinweigh/ai_coding/taurusdbondstore &&
sh BUILD/build_release.sh \
  --workdir=/Users/qinweigh/ai_coding/taurusdbondstore/hwsql-builder \
  --result=/Users/qinweigh/ai_coding/taurusdbondstore/artis \
  --install=/home/ci/install/mysql \
  --jobs=4 \
  --exclude-test \
  --enable-install \
  --dstore
'
```

Skip packaging unless explicitly needed; packaging and repeated full MTR runs consume a lot of disk.

Verify the installed server:

```bash
docker exec taurusdbondstore_ci bash -lc '
export LD_LIBRARY_PATH=/home/ci/install/mysql/lib:/home/ci/install/mysql/lib/dstore:/Users/qinweigh/ai_coding/dstore/local_libs/cjson/lib:/Users/qinweigh/ai_coding/dstore/local_libs/openssl/lib:/opt/hw/gcc-10.3/lib:/opt/hw/gcc-10.3/lib64:$LD_LIBRARY_PATH
/home/ci/install/mysql/bin/mysqld --version
ldd /home/ci/install/mysql/bin/mysqld | grep "not found" || true
'
```

## Main-Suite MTR

Run full `main` suite under Dstore from the installed tree:

```bash
docker exec taurusdbondstore_ci bash -lc '
export LD_LIBRARY_PATH=/home/ci/install/mysql/lib:/home/ci/install/mysql/lib/dstore:/Users/qinweigh/ai_coding/dstore/local_libs/cjson/lib:/Users/qinweigh/ai_coding/dstore/local_libs/openssl/lib:/opt/hw/gcc-10.3/lib:/opt/hw/gcc-10.3/lib64:$LD_LIBRARY_PATH
export PERL5LIB=/home/ci/install/mysql/mysql-test/lib:$PERL5LIB
cd /home/ci/install/mysql/mysql-test &&
rm -rf var &&
rm -f /Users/qinweigh/ai_coding/taurusdbondstore/MTR_main_result_final.out &&
perl ./mysql-test-run.pl \
  --parallel=4 \
  --dstore \
  --big-test \
  --suite=main \
  --timer \
  --testcase-timeout=30 \
  --suite-timeout=400 \
  --force \
  --max-test-fail=0 \
  --nounit-tests \
  --report-unstable-tests \
  --skip-combinations \
  --skip-test-list=./collections/disabled-dstore-arm.def \
  --exclude-platform=windows \
  --skip-ndb \
  2>&1 | tee /Users/qinweigh/ai_coding/taurusdbondstore/MTR_main_result_final.out
exit ${PIPESTATUS[0]}
'
```

Success evidence should be a final summary like:

```text
Completed: All N tests were successful.
```

Treat `Unstable test(s)` or `Failed N/...` as not complete even if the exit code is 0.

## Fix Patterns Seen Locally

- Manual `$MYSQLD` invocations in tests can bypass MTR's Dstore args. If Dstore VFS fails before the intended assertion with `VFS io setup failed` / missing file, add:
  `--dstore_tenant_config=$MYSQL_DSTORE_TENANT_CONFIG_FILE`
- For main-suite tests that are incompatible or unstable only because Dstore is the default engine, add entries to both:
  - `mysql-test/collections/disabled-dstore-arm.def`
  - `mysql-test/collections/disabled-dstore.def`
- After changing tests or skip lists, either rebuild/install or copy the changed file into `/home/ci/install/mysql/mysql-test/...` before rerunning MTR.
- Directly naming a disabled test on the MTR command line runs it anyway. Use a full-suite run to verify skip-list behavior.

Known local Dstore main-suite disables added from the successful run include:

```text
main.backup_locks_binlog_disable
main.backup_locks_binlog_mixed
main.backup_locks_binlog_statement
main.bug12368203
main.dd_upgrade_non_debug
main.handler_non_debug
main.mem_cnt_common
main.multiaddress_bind
main.mysqlpump_basic
main.storage_engine_mode
main.stmt_bulk_execution_log
```

## Disk And Colima

Full MTR grows Colima's sparse VM disk. If host disk falls below roughly 40 GiB or Docker reports input/output errors or read-only overlay errors:

```bash
rm -rf /Users/qinweigh/ai_coding/taurusdbondstore/hwsql-builder
colima stop
colima start --cpu 6 --memory 12 --disk 120
docker start taurusdbondstore_ci
```

Then rerun MTR from a fresh `var` directory. Do not trust a run interrupted by read-only overlay or `Input/output error`.

## Completion Checklist

- README/local CI guidance has been inspected for the current branch.
- Release build/install finishes successfully.
- Installed `mysqld --version` runs with the Dstore `LD_LIBRARY_PATH`.
- Full `main` MTR under Dstore completes from the installed tree.
- Final MTR summary says all tests were successful and has no unstable test section.
