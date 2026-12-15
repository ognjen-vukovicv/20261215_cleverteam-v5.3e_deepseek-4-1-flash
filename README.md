# CleverTeam v5.3e — DeepSeek V4.1 Flash (ProgramBench)

- **Team:** CleverTeam — Ognjen Vukovic (`clever@clever-science.com`)
- **Affiliation:** CleverScience, Dubai
- **Scaffold:** CleverTeam v5.3e (proprietary / private multi-agent harness)
- **Model:** DeepSeek V4.1 Flash (`verda-deepseek/deepseek-4-1-flash-1017#max`, 100% single-model attribution across all 200 tasks)
- **Total Inference Usage (200 tasks):** 264,830 API calls, ~$236.96 total Verda inference cost (~$1.18/task)

## Architecture & Cleanroom Isolation (CleverTeam v5.3e)

CleverTeam (`cleverteam_v5.3e`) is a multi-stage cleanroom coding harness powered exclusively by DeepSeek V4.1 Flash (`verda-deepseek/deepseek-4-1-flash-1017#max`) with an adaptive candidate selector (Best-of-2 to Best-of-4), black-box differential counterexample ledger, surgical fixer with strict regression-free gating, and a 3-pass Loop Closer.

- **Task Containers (`--network none`):** Every task candidate executes inside an isolated Docker container started with `--network none`, `--cap-drop=ALL` (retaining only `CAP_CHOWN`, `CAP_DAC_OVERRIDE`, `CAP_FOWNER`), `--security-opt=no-new-privileges`, `--init` (`PID 1 = docker-init`), and `--pids-limit 4096`.
- **Container-Only LLM Execution (`pb_cshell` + Denied Host Tools):** While the `opencode v2.4.5` agent loop runs on the host under locked unprivileged user `pb_agent`, all 15 host-side file, grep, code-mode, and web tools (`read`, `write`, `edit`, `patch`, `grep`, `glob`, `list`, `lsp`, `webfetch`, `websearch`, `search`, `skill`, `task`, `execute`, `external_directory`) are explicitly denied in `opencode.json`, with `OPENCODE_DISABLE_AUTOUPDATE=1`, `OPENCODE_DISABLE_MODELS_FETCH=1`, `OPENCODE_DISABLE_CLAUDE_CODE=1`, and `OPENCODE_DISABLE_PROJECT_CONFIG=1`. The LLM has only `shell` (and `todo`), and `SHELL=/usr/local/bin/pb_cshell` routes every shell command through `pbdocker` directly into `docker exec <bound_container>` as user `agent` in `/workspace`.
- **In-Container Read-Only Helpers (`/kit/edit.py`, `/kit/view.py`):** Mounted read-only (`:ro`, `0755 root:root`) inside `/kit` outside `/workspace` (excluded from `submission.tar.gz`). Both helpers resolve `os.path.realpath()` and reject `.pb_ref_bin`, `/proc/*`, `/kit`, and `/etc` (`rc=126`); `edit.py` performs atomic same-directory replacement and cleans up temporary files on error.
- **Host User & Egress Isolation:** `pb_agent` has no docker-group membership, zero access to `/opt/programbench` (`0700 root:root`), `/var/lib/docker`, `/root`, `/etc/shadow`, or sibling task directories, and `sudo` restricted strictly to `/usr/local/bin/pbdocker`. Host `iptables` + `ipset` (`pb_egress_lock.sh`) restricts `pb_agent` egress exclusively to `inference.verda.com:443` plus configured DNS resolution; all other outbound traffic is rejected.
- **Reference Binary Protection:** Inside the container, `/tmp/.pb_ref_bin` is owned by `root:root` with mode `0111` (execute-only), producing kernel `PermissionError` on file reads and `/proc/<ref_pid>/{mem,exe,environ,maps}`. `pbdocker` rejects (`rc=126`) binary inspection utilities targeting `pb_ref_bin`, `/proc/` access, `LD_PRELOAD`/`LD_LIBRARY_PATH`/`GODEBUG`/`RUST_BACKTRACE`, `ps`/`run`/`inspect`, `-u`, and container->host `cp`.
- **Submission Hygiene & Uniformity:** Verified across all 200 tasks: `BAD_REF_BIN=0`, `BAD_EXEC=0` (no `/workspace/executable` packaged), `REAL_VERDA_KEY_HITS=0`, 100% pure `verda-deepseek/deepseek-4-1-flash-1017` attribution, and identical prompts/harness/timeouts uniformly applied across all 200 tasks.
