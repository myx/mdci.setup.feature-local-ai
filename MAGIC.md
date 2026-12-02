# MAGIC.md — setup.feature-local-ai

Maintainer notes for the optional local AI feature. Users read `README.md`. How the packages compose: `../MAGIC.md`.

## What is true of the mechanism

- Parts are tokens of one command, `mdci-local-ai` (`data/local-ai/mdci-local-ai`). The deploy fragments do no work of their own: they call the staged copy at `${MDCI_FILES_PATH}/local-ai/mdci-local-ai`. The installed copy in `/usr/local/sbin` is the same file.
- The feature declares nothing a project must supply and installs nothing by default. `MDCI_LOCAL_AI_PARTS` empty means folders, user, config and the command only; no package, no download.
- Deploys are additive. A part leaves only by `MDCI_LOCAL_AI_REMOVE` or by hand. A part dropped from `MDCI_LOCAL_AI_PARTS` stays installed.
- The project has no `Requires:` (like `setup.feature-monit`). It does not call `myx.common`, so it need not require `standard/setup.feature-myx.common`. It makes the service user with `pw` and installs its own rc scripts from `data/local-ai/rc.d/`, so it does not depend on the floor's `os-services-rc.d` contract having run first.
- `data/local-ai` uses `sync-source-files:*`, the project and its dependents, like the other feature contracts.

## One fixed data folder

- `/var/db/mdci-local-ai` is a constant, not a variable. The model list path in the README is a contract that tooling reads without knowing the install variables, so a variable path would break it. A different disk is a mount or a link.
- Nothing is written to a home folder, and nothing to `/tmp`: downloads go to `<file>.part` beside the target, the probe WAV to `run/`, rewritten files to `*.new` in the same folder and renamed. The chat engine runs with `HOME` and its working folder at `cache/` and its models at `ollama/`, both owned by `mdci-ai` (measured on the MDV rig, 2026-12-02: a runner started with the working folder `/root`, which `mdci-ai` cannot read, aborts in `std::filesystem::current_path`).
- `models.json` and `models.ini` are written whole and renamed, so a reader never sees a half file. Both are derived: only a model with its file present and its `state/<id>.ok` marker counts as installed. The marker is written only after the checksum matched. The chat engine does not read `models.ini`, and no reader of it was found in the tooling; it is still written as before, until its owner says to drop it.

## Checksums

- `models.tsv` carries the SHA-256 and size that the publisher lists (the Hugging Face LFS object ids, read 2026-10-26; the `qwen3.5-4b` rows again 2026-12-02). A changed row needs both fields read again from the publisher; a hash taken from a download is not a reference.
- A mismatch removes the partial file and fails. A `.part` of exactly the expected size is hashed without a new download; a shorter one is resumed.

## Engines and packages

- Chat engine: `ollama`, from 2026-12-02. Measured on the MDV rig (FreeBSD 15.1, 2 CPUs, 8 GB, the same Qwen3.5-4B Q4_K_M GGUF), 2026-12-02:

  | | prompt tokens read per second | tokens written per second | other |
  |---|---|---|---|
  | package `llama-cpp` (`llama-server`), 2 threads | 3.4 | 2.6 | |
  | package `ollama` 0.34.3 | 31.5 | 11 to 16 | uses AVX2 and AVX-512; an OpenAI-wire tool call answered right in 23 s; a repeated 3,277-token prompt served from its cache in 0.24 s |

- FreeBSD: package `ollama` provides `ollama`; the name is as installed on the rig, and was not read from FreshPorts. `audio/whisper.cpp` (1.8.4_2) ships `bin/whisper-server` and `bin/whisper-cli` and no rc script. Our rc scripts run the services: they need the dedicated user, the loopback bind and the data folder, and `ollama_enable`, if the package has such a variable, is never set by this feature.
- macOS: Homebrew `ollama` and `whisper.cpp`. Homebrew refuses root, so the command runs `brew` as `SUDO_USER`. No launchd job is shipped; `serve` is run by hand, as a user who can write `cache/` and `ollama/`.
- Linux (the Ubuntu floor, `setup.machine-mgpu`): not supported by this command yet. `setup.machine-mgpu` serves Ollama today (see Open).
- One endpoint serves every installed chat model, each by its manifest id (`qwen3.5-4b-q4_k_m`, `qwen3.5-4b-q8_0`, ...): for every installed chat model the command makes an ollama model of that name. `ollama create <id> -f <data>/ollama/Modelfile.<id>` reads a Modelfile of two lines: `FROM <path of the GGUF>` and `PARAMETER num_ctx <tokens>`. Relied on from the Ollama docs (read 2026-12-02 at `raw.githubusercontent.com/ollama/ollama/main/docs/modelfile.mdx` and `.../docs/faq.mdx`): `FROM` takes a GGUF file as an absolute path or relative to the Modelfile; `num_ctx` sets the context window (default 2048 there; the FAQ gives 4096 as the server default); `OLLAMA_MODELS` sets the model folder; `OLLAMA_KEEP_ALIVE`, `OLLAMA_NUM_PARALLEL` and `OLLAMA_MAX_LOADED_MODELS` are server settings (the last defaults to 3 for CPU inference).
- When a model is made: at every `refresh` where the chat endpoint answers, and `install` (after the service start, which waits up to 60 s for `/api/version`), `start`, `restart` and `list --json` all refresh. A model listed by `ollama list` whose Modelfile is as the command would write it is left alone, so a second refresh makes nothing. A model that `ollama` lost, or whose Modelfile differs (`LAI_CHAT_CTX` or the profile changed), is made again. While the endpoint is down nothing is made and nothing is waited for.
- Who runs the client: on FreeBSD as root, `ollama` runs as `mdci-ai` through `su -m mdci-ai -c`, with `HOME`, working folder and `OLLAMA_MODELS` in the data folder; so that nothing the client writes under `cache/` belongs to root (an ollama client is expected to keep a key under its home; not measured here). Elsewhere it runs directly as the caller.
- `uninstall` of a chat model, of `chat`, or of `all` runs `ollama rm <id>` for every chat model whose file it removes, before the engine package goes (`all` takes the chat models before `chat-engine`). With the chat endpoint down it prints a warning naming the model left, and removes the files.
- Procfs: `setup` still mounts it and adds the fstab line (see the rig test). The llama.cpp router needed it. `ollama` starting its runner was measured working on the rig with procfs mounted; whether it needs procfs is not established, so the setup is kept.
- `shared-cpu` default is `qwen3.5-4b-q4_k_m` (2.6 GB file, about 3.0 GB by the install check, sizes in GiB as the README gives them), which fits a 4 GB guest with room for the system. `qwen3.5-4b-q8_0` (about 4.9 GB by the check) stays as a non-default row and is installed by its id on a host with the RAM. The install check still counts the GGUF alone. `ollama create` is expected to store a copy of the file under `ollama/`, which would double the disk a model takes; that was not measured, and `plan.download_bytes` and `plan.reclaim_bytes` count the file once.

## Services

- `mdci_ai_chat` and `mdci_ai_stt` run `mdci-local-ai serve <part>` under `daemon(8)` as `mdci-ai` (uid 583), restarting after 10 seconds. The pid file is `/var/db/mdci-local-ai/run/<name>.pid`: `setup` gives that folder to `mdci-ai` (mode 750), `daemon -P` writes there as that user, and root reads it for `stop` and `status`. `pidfile` and the `-P` path are one variable in each rc script. `serve` exits 78 with a warning when the engine or a model is missing, or the working folder cannot be entered, so an enabled service with nothing to serve retries every 10 seconds and logs the reason, and does not spin. The rc scripts are unchanged by the engine change.
- The service is enabled by `sysrc` when the engine is installed, and started only when a model of that part exists. `install` exits 1, after its last refresh, when a service that should start does not, and names the part; a part with no model yet is a warning and does not change the exit. The deploy fragment `1.install` prints that exit as a warning and exits 0.
- `serve chat` changes to `cache/` and runs `ollama serve` with `OLLAMA_HOST` the chat address, `OLLAMA_MODELS` `<data>/ollama`, `OLLAMA_KEEP_ALIVE=24h` (the prompt cache lives with the loaded model), `OLLAMA_NUM_PARALLEL=1` and `OLLAMA_MAX_LOADED_MODELS` 1 on `shared-cpu`, 2 on `big-cpu` and `gpu`. It passes no thread flag: the ollama default, the physical cores, is what was measured. `HOME` is `cache/`, as for the speech part.
- The context of each chat model is a parameter of its ollama model (`PARAMETER num_ctx`), set when the model is made: 8192 on `shared-cpu`, 16384 on `big-cpu`, 32768 on `gpu`, unless `LAI_CHAT_CTX` in `local-ai.conf` names a number of tokens (empty means the profile default; `setup` refuses a value that is not digits). A change applies once `refresh`, `restart` or `install` has made the model again; that a model already loaded is reloaded with the new context at its next request was not checked, and `restart` is the certain way.
- `LAI_CHAT_ARGS` is gone: it carried `llama-server` flags and nothing else read it. A line of it in an existing `local-ai.conf` is ignored and is not written back by the next `setup`. `LAI_STT_ARGS` is still appended to the `whisper-server` flags.
- Bind addresses are validated as loopback in `conf_write`. A non-loopback listen needs a code change, on purpose: no credentials exist on these endpoints.
- The rc scripts run the service as `mdci-ai` through rc.subr (`${name}_user`), and `daemon` gets no `-u`. With `-u` and `-R`, daemon drops its own privileges first, so every restart of its child fails with `initgroups ... Operation not permitted` (measured on the MDV rig).
- The chat endpoint is probed on `GET /api/version`; `models.json` carries that URL as `health`. `run_chat` and `ask` use `POST /v1/chat/completions`.

## Check

- `check` exits 1 only when an installed part does not run or a model size differs. A part not installed is not a failure.
- `check --parse` prints the same facts as `key: value` lines on stdout (first line `local-ai: installed | not installed | broken`, then `host.*`, `engine.*` and, for every model of the manifest, `part.<id>.{part,state,disk_bytes,expected_bytes,memory_bytes,running}`). A model is installed only with its file of the manifest size and its marker; the file without the marker, the marker without the file and a wrong size are `broken`. The check fragment prints it when `MDCI_CHECK_PARSE=1`; the human report is unchanged. The console's `--manager-feature-list` reads it, and `install --dry-run --parse` and `uninstall --dry-run` give the plans (`plan.*` lines) it shows before an action. `ask <model-id>` and `transcribe [wav]` make one request to the running part and print the server's JSON; the prompt reaches curl on its stdin, never on a command line. `stt-engine` is a part token of its own (the whisper.cpp package and service, no model). The test is `myx.distro-agents/sh-test/config/AgentsLocalAiCheckParse.test.sh`, which runs a copy of the command with its data folder pointed into a rig.
- `--run` makes a real request: a one-token chat completion to the first installed chat model, and a one-second silent WAV (written by `printf` in the command) to `/inference`. The chat probe loads the model, so it can take long on a shared CPU.

## Naming

- Per `../MAGIC.md`: `mdci`, never a customer. The user, the rc names, the variables and the folder are `mdci-ai`, `mdci_ai_*`, `MDCI_LOCAL_AI_*`, `mdci-local-ai`.
- uid 583 and gid 583 follow the neighbours (`setup.machine-mgpu` 581 and 582, `setup.machine-mdci` 181). Nothing checks that 583 is free on a given host.
- Help pairing: the command has no `sh-lib` entry, so there is no `Help.*.help.md` pair; `mdci-local-ai help` prints its own syntax.
- A fragment comment holds no apostrophe (the generated installer passes through `bash 3.2`); messages follow the grammar in `../setup.machine-mdci/MAGIC.md`.

## Verified and not verified

- Checked: `dash -n`, `sh -n` and `bash -n` on the command; the rig test `AgentsLocalAiCheckParse` (the command copied with its data folder, rc folder and procfs file in a rig, stand-ins for the host tools including `ollama`, `su` and `pkg`): the rc script pid file and `-P` path, `serve chat` (arguments, environment, working folder, no model, no engine, no cache folder), `setup` on FreeBSD mounting procfs and adding its fstab line once, giving the ollama folder to the service user and refusing a `LAI_CHAT_CTX` that is not digits, the ollama model made once per installed chat model with the profile or configured context and by the service user, made again on a changed context or a lost model, none while the endpoint is down, the probe on `/api/version`, `uninstall` removing the ollama model before the engine package, the package name `ollama` on FreeBSD and Darwin, the shipped manifest defaults and the shared-cpu memory fit, and `install` exit and refresh with a failing service. The Ollama documents named above were read.
- Measured on the MDV rig, 2026-12-02 (numbers in Engines and packages): throughput, the tool call, the prompt cache, and the runner started under procfs. Measured earlier on FreeBSD 15.1 rig guests: `daemon -P` into `/var/run` as `mdci-ai` is refused.
- Not verified without the rig, and not covered by the stand-ins for `service`, `sysrc`, `pw`, `chown`, `mount`, `sysctl`, `su`, `pkg` and `ollama`:
  - the rc scripts running `serve chat` as `ollama serve` under `daemon -R`, and the 60 s wait for `/api/version` being enough on the 2-CPU guest;
  - `su -m mdci-ai -c "cd ... && exec env ... ollama ..."` on FreeBSD 15.1 with root's own shell, and `ollama create` reading the GGUF and the Modelfile as `mdci-ai`;
  - the id the model list shows: ollama names a created model `<id>:latest`, and whether `GET /v1/models` lists `<id>` or `<id>:latest` was not read; the `local` harness reads those ids (`AgentsLocalHarness.sh --list-models`);
  - whether `ollama create` copies the GGUF into `ollama/` (see above);
  - whether `ollama` needs procfs;
  - a context change reaching a model that is already loaded;
  - macOS: the folders `cache/` and `ollama/` are made by `setup` for the user who ran it, and `serve` needs them writable by the user who runs it; not tried.

## Open

- `whisper-server` request fields (`file`, `response_format`) and `GET /` as a liveness answer are taken from upstream usage, not from the port.
- `daemon -R` (restart delay) is assumed on the target FreeBSD releases.
- Unix socket serving is not provided; whether `OLLAMA_HOST` takes a socket path is not established.
- `setup.machine-mgpu` runs Ollama on `127.0.0.1:11434` behind its TLS gateway; this feature now serves Ollama on 8181 as its own instance with its own model folder. Whether the GPU machine takes this feature and drops its own Ollama is a decision for its owner.
- `models.ini` has no reader found and the engine does not use it; whether to stop writing it is a decision for the owner of the model list contract.
- An uninstall while the chat endpoint is down leaves the ollama model, and its stored copy of the file if there is one; the next install of the model finds it listed. It is removed with `ollama rm`, or by `uninstall --purge`.
- The LanceDB embedding model (`potion-base-8M`) is a different project and is not here.
- The Slack voice-message integration and the `local` wrapper are other builders; they read `models.json` and call the endpoints.
