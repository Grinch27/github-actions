# github-actions
workflows for general github actions

## Architecture

A shared library of 28 composite actions (`.github/actions/`), six standalone test workflows (`.github/workflows/`), and local regression scripts (`tests/`). Consumers execute actions inside their own jobs; the library does not build or publish their products itself. No `workflow_call` or container action is declared at the source revision below.

### Shared action interfaces

```mermaid
flowchart LR
    U(["Consumer workflows"]):::entry
    subgraph R["Runner selection"]
        direction LR
        RR(["runner-images README"]):::external --> RI("resolve-runner-image"):::core
    end
    subgraph E["Build environment"]
        direction TB
        EI("env-indocker<br/>OpenWrt / U-Boot initialization"):::core
        ET("env-toolchain<br/>toolchain lifecycle"):::core
    end
    subgraph I["Independent utilities"]
        direction TB
        D("check-actions / check-toolchain<br/>check-indocker / run-sudo / fix-indocker"):::utility
        G("git-rev / git-clone<br/>revision metadata"):::utility
        F("compress-xz / file-split<br/>file processing"):::utility
    end
    U -->|"uses"| RI
    RI -->|"RUNNER_IMAGE"| J(["Caller job<br/>native or container"]):::entry
    J -->|"uses"| EI
    J -->|"uses directly"| ET
    J -->|"optional uses"| D
    J -->|"optional uses"| G
    J -->|"optional uses"| F
    EI -->|"job environment"| B(["Caller build"]):::result
    ET --> B
    G -->|"git_desc / metadata"| O(["Caller outputs"]):::result
    F -->|"compressed / split files"| O
    B --> O
    classDef entry fill:#dce7f0,stroke:#8093a4,color:#263746;
    classDef core fill:#e0ebe2,stroke:#809889,color:#263d30;
    classDef utility fill:#eae3ef,stroke:#9988a4,color:#382c42;
    classDef external fill:#eee9de,stroke:#a69a83,color:#453c2b;
    classDef result fill:#dcece9,stroke:#799b96,color:#25423e;
    linkStyle 0,3,4,5,6,7 stroke:steelblue,stroke-width:1.5px;
    linkStyle 2,8,9,10,11,12 stroke:teal,stroke-width:1.5px;
```

Actions are individually callable; optional branches are not a mandatory pipeline. `git-clone` currently queries GitHub revision information rather than cloning a repository. `git-rev` writes `git_desc`; `git-clone` writes both `git_desc` and `tag_release`. Consumer examples: [U-Boot build](https://github.com/Grinch27/uboot-mtk-compiler/blob/9dddf23bf05355c81acada75a71b75fe879ac4ac/.github/workflows/uboot_allinone.yml#L200-L253) and [Docker artifact processing](https://github.com/Grinch27/docker-builder/blob/2eb417f76cdb6072aa9f7ae5dc2bb9c44d5a54df/.github/workflows/download_artifact.yml#L295-L323).

### Common environment initialization

```mermaid
flowchart TB
    IN(["Caller job / custom_env / PATH_build"]):::entry
    subgraph ENV["env-indocker"]
        direction TB
        DET("check-indocker<br/>native / container / unknown"):::core
        OK{"Recognized?"}:::core
        LOAD("input-custom: load<br/>validate overrides"):::core
        APT("apt-openwrt<br/>batch APT dependencies"):::core
        TOOL("env-toolchain<br/>configure tools"):::core
        DISK("setup-disk<br/>workspace allocation"):::core
        PATHS("input-custom: paths<br/>prepare directories"):::core
        DET --> OK
        OK -->|"native / container"| LOAD
        LOAD -->|"GITHUB_ENV"| APT
        APT -->|"apt_index_ready=true"| TOOL
        TOOL --> DISK --> PATHS
    end
    IN --> DET
    OK -->|"unknown"| STOP(["Fail before initialization"]):::failure
    subgraph TC["env-toolchain"]
        direction TB
        CLEAN("Optional cleanup<br/>purge-snap / clean-runner<br/>clean-docker_image"):::utility
        VER("resolve-toolchain-version<br/>APT candidates + overrides"):::utility
        COMP("GCC / Clang / AArch64<br/>purge, setup, switch"):::utility
        JAVA("purge-jdk / setup-java"):::utility
        DOCK("setup-docker / setup-qemu-action"):::utility
        CHECK("check-toolchain<br/>diagnostics"):::utility
        CLEAN --> VER --> COMP --> JAVA --> DOCK --> CHECK
    end
    TOOL -.->|"expands to"| CLEAN
    PATHS --> OUT(["Prepared job / PATH_build"]):::result
    classDef entry fill:#dce7f0,stroke:#8093a4,color:#263746;
    classDef core fill:#e0ebe2,stroke:#809889,color:#263d30;
    classDef utility fill:#eae3ef,stroke:#9988a4,color:#382c42;
    classDef failure fill:#f2dfdf,stroke:#b58b8b,color:#563030;
    classDef result fill:#dcece9,stroke:#799b96,color:#25423e;
```

`env-indocker` disables the three cleanup actions, passes `prepare_container` only for the container case, and passes toolchain overrides through the job environment. Within `env-toolchain`, installation, switching, purge and diagnostic stages are conditional; version resolution runs unconditionally. `setup-disk` detects the environment again, emits its own `workspace_mode` output, checks workspace safety and can use loop/LVM or a guarded directory fallback. Root commands run directly; non-root commands require non-interactive sudo. External dependencies include Ubuntu APT repositories, Docker's APT repository, `actions/setup-java`, and `docker/setup-qemu-action`. See [env-indocker](https://github.com/Grinch27/github-actions/blob/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d/.github/actions/env-indocker/action.yml#L10-L71), [env-toolchain](https://github.com/Grinch27/github-actions/blob/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d/.github/actions/env-toolchain/action.yml#L110-L242), [setup-disk](https://github.com/Grinch27/github-actions/blob/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d/.github/actions/setup-disk/setup-disk.sh), and [apt-openwrt](https://github.com/Grinch27/github-actions/blob/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d/.github/actions/apt-openwrt/action.yml).

### Test and maintenance paths

```mermaid
flowchart LR
    PUSH(["Filtered push / dispatch"]):::entry
    MAN(["Manual dispatch"]):::entry
    subgraph CI["Standalone test workflows"]
        direction TB
        N("test-workflow.yml<br/>native action probe"):::core
        C("test-workflow_indocker.yml<br/>container toolchain and action probe"):::core
        G("code_dev.yml<br/>GCC source matrix"):::core
        S("test-run-sudo.yml<br/>cross-step privilege wrapper"):::core
        P("test-inline-run-sudo.yml<br/>native / container P0 checks"):::utility
        M("test-dynamic-container.yml<br/>container object / null matrix"):::utility
    end
    PUSH --> N
    PUSH --> C
    PUSH --> G
    PUSH --> S
    MAN --> P
    MAN --> M
    P --> V("tests/verify_p0.py"):::utility
    N --> LOG(["CI jobs / logs"]):::result
    C --> LOG
    G --> LOG
    S --> LOG
    V --> LOG
    M --> LOG
    LOCAL(["Local validation"]):::entry --> T("tests/test_shared_actions.py"):::utility
    T --> RESULT(["Test results"]):::result
    classDef entry fill:#dce7f0,stroke:#8093a4,color:#263746;
    classDef core fill:#e0ebe2,stroke:#809889,color:#263d30;
    classDef utility fill:#eae3ef,stroke:#9988a4,color:#382c42;
    classDef result fill:#dcece9,stroke:#799b96,color:#25423e;
```

The default native probe resolves toolchain versions; the default Docker probe resolves versions and runs `check-toolchain`. These probes do not establish full `env-indocker` or `apt-openwrt` coverage. Test definitions and triggers: [workflows at the source revision](https://github.com/Grinch27/github-actions/tree/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d/.github/workflows). Regression scripts: [tests](https://github.com/Grinch27/github-actions/tree/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d/tests).

Separately, [docs/agents/part-i.md](docs/agents/part-i.md) is the shared AGENTS.md Part I policy source. [Maintenance instructions](docs/agents/README.md) define manual propagation to registered repositories, preserving their project-specific Part II; there is no scheduled synchronization workflow.

Architecture evidence is pinned to source revision [`5613ba8`](https://github.com/Grinch27/github-actions/tree/5613ba80c0ba8a2dd9dd36167f04c0e17a18f14d). Diagrams describe declared interfaces and execution paths, not an assertion that every branch has passed integration tests. Action refs and upstream packages can change over time; consumers and runtime coverage outside the inspected files are not exhaustive.
