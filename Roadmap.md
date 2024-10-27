A rough sketch of what I want to do in case you wonder where the project is headed or what contributions would be appreciated.

```mermaid
flowchart TB
    subgraph legend
        direction TB
        style done stroke:DodgerBlue
        style started stroke:GoldenRod
        style prioritized stroke:FireBrick
        
        prioritized-- requirement -->started 
        prioritized-. prioritization .->done 
        
        internal[activity or artifact]
        external(external event)
    end
    
    %% Unlock parallel work.
    %% Reduce merge conflicts.
    ab-lib[acap-build lib]
    style ab-lib stroke:DodgerBlue
    
    %% API regularization.
    %% Lower threshold for upstream SDK to adopt and help maintain toolchain.
    ab-bin[acap-build binary]
    
    %% Facilitate relocating the SDK
    %% Unlock parallel work.
    %% Reduce search space in case of regressions.
    bypass-ab[bypass external acap-build]
    style bypass-ab stroke:GoldenRod
    
    lic-template[use generated license in template]
    
    %% Avoid dependency on external build system like make
    lic-script[generate license from build script]
    
    %% With apt-installable dependencies only
    debian[Debian support]
    
    %% With apt-installable dependencies only
    ubuntu[Ubuntu support]
    
    %% With brew-installable dependencies only
    macos[MacOS support?]
    
    x86[non-x86-64 host support?]
    
    %% Cross compiling with e.g. OpenSSL does not seem to work
    ubuntu-xc[Cross compile on Ubuntu]

    %% For makefiles to work well, targets must produce a file with a name that is known in advance.
    %% This is one of the things that have made integrating acap-build into make and, presumably,
    %% other build systems annoying.
    make[Make compatibility]
    
    ab-bin --> ab-lib
    bypass-ab --> ab-lib
    bypass-ec --> bypass-ab
    bypass-mp --> bypass-ab
    lic-template --> lic-script
    lic-script -.-> debian
    debian --> bypass-ec
    debian --> bypass-mp
    x86 -.-> debian
    make -.-> debian
    ubuntu -.-> debian
    ubuntu --> ubuntu-xc
    macos -.-> ubuntu

    %% The process is roughly the same for all the wrappers
    subgraph C API wrappers
        c-ergo[finalize ergonomic API]
        c-unstable[mark ergo bindings as unstable]
        c-stable(stable release of C API)
        c-draft[initial implementation]
        c-api[review flex API]
        style c-api stroke:FireBrick
        c-safety[review safety]
        style c-safety stroke:FireBrick
        c-zero[publish 0.y.z]
        c-one[publish 1.0]

        c-ergo --> c-draft
        c-safety --> c-draft
        c-api --> c-draft
        c-zero --> c-draft
        c-one --> c-unstable
        c-one --> c-stable
        c-one --> c-zero
        c-one --> c-api
        c-one --> c-safety
    end
    c-zero --> c-names[finalize C API wrapper crate names]
```