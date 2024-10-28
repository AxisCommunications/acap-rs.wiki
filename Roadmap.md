This is a rough sketch of what I want to do.
The intention is that it will:
- Help users understand what to expect and suggest changes
- Help would-be contributors identify tasks.
  Note that other improvements are welcome as well if they fit the larger goals of the project.

Notes:
- Depending on the rendered requirement (solid) and prioritization (dashes) lines may or may not be distinguishable.
- The chart looks better in programs where the elk rendered is supported. 



```mermaid
flowchart TB
    %%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%

    subgraph legend [Legend]
        direction TB
        style done stroke:DodgerBlue
        style started stroke:GoldenRod
        style prioritized stroke:FireBrick
        
        %% Prerequisites are not always hard, oftentimes it just means that it is a sensible way
        %% to arrange activities where one facilitates the next.
        prioritized-- (prerequisite) -->started
        %% If the prerequisite will be done, it should be done before
        prioritized-- order(-only prerequisite) -->done
        %% This is an even weaker constraint; there is no real benefit from doing one before the
        %% other but to build a tall DAG is easier to view than a wide DAG and indicating the
        %% order in which I would undertake activities makes is easier to see how far away they
        %% are.
        other-. prio(ritization) .->started
        
        internal[activity or artifact]
        external(external event)
        objective([objective])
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
    119[Enable bypassing acap-build]
    style 119 stroke:DodgerBlue
    
    %% If these two can be bypassed then the build tools have no more dependencies that cannot be
    %% easily installed with the system package manager.
    bypass-ec[Bypass eap-create]
    bypass-mp[Bypass manifest2packageconf]
    style bypass-mp stroke:GoldenRod
    schema-validation[Implement schema validation]
    
    lic-template[Use generated license in template]
    
    %% Avoid dependency on external build system like make
    lic-script[generate license from build script]
    
    %% With apt-installable dependencies only on Debian
    debian([Rust and apt deps only])
    
    %% With apt-installable dependencies only
    ubuntu[Ubuntu support]
    
    %% With brew-installable dependencies only
    macos[MacOS support?]
    
    x86[Non-x86-64 host support]
    
    %% Cross compiling with e.g. OpenSSL does not seem to work
    ubuntu-xc[Cross compile on Ubuntu]

    %% For makefiles to work well, targets must produce a file with a name that is known in advance.
    %% This is one of the things that have made integrating acap-build into make and, presumably,
    %% other build systems annoying.
    %% Another source of friction is that the architecture a.k.a target names are different in an
    %% ACAP context compared to a Cargo context.
    make[Make compatibility]
    
    117[Don't invalidate Cargo caches]
    style 117 stroke:DodgerBlue

    %% Checking generated files is clumsy because it depends on having previously made `check_all`.
    %% It also seems redundant to build all apps three times in CI counting the host workflow.
    118[Streamline CI]
    style 118 stroke:DodgerBlue
    
    %% Ability to install the ACAP SDK without running as root
    rootless([Rootless installation])
    style rootless stroke:DodgerBlue
    %% Ability to install multiple, concurrent versions of the ACAP SDK on one machine.
    concurrent([Concurrent SDK versions])
    style concurrent stroke:DodgerBlue
    %% Gf the Rust port of build tools prove valuable and get adopted upstream there would be more
    %% resources to maintain them instead of fewer resources to keep up with the official tools.
    %% I think that demonstrating that a drop-in replacement can be built would help with this.  
    maintenance([acap-build maintenance])
    
    %% Explore what an API using loading instead of linking would look like.
    %% Potential advantages of this include not needing the SDK at build time.
    %% A good place to start is the License Key API since it is so small.
    loading-zero[Explore libloading]
    loading-one[Adopt libloading]
    
    %% CI takes >10 minutes, I expect some basic caching should more than half this.
    %% Although I suspect caching the docker builds could prove annoying.
    cache[Use caches in CI]
    %% The CI often fails because npm could not be installed.
    %% This is annoying and erodes trust in CI.
    npm[Robust installation of npm in CI]

    c-names[Finalize C API wrapper crate names]
    
    asdk-publish([cargo-acap-sdk installable from crates.io])
    cab-publish([cargo-acap-build installable from crates.io])
    
    99[locally reproducible builds]
    style 99 stroke:DodgerBlue
    rfc3127(trim-paths)
    reproducible[fully reproducible builds]

    ab-bin --> ab-lib
    maintenance --> ab-bin
    118-->117
    reproducible-->99
    reproducible-->rfc3127
    119-->99
    119-->118
    119 --> ab-lib
    rootless --> 119
    concurrent --> 119
    bypass-ec --> 119
    bypass-mp --> 119
    schema-validation --> 119
    lic-template --> lic-script
    lic-script -.-> 119
    debian --> bypass-ec
    debian --> bypass-mp
    x86-. prio .->debian
    make -.-> debian
    ubuntu -.-> debian
    ubuntu --> ubuntu-xc
    macos -.-> ubuntu
    %% I think having a consistent naming scheme is helpful for users
    asdk-publish-->c-names
    cab-publish-->c-names
    c-zero --> c-names
    c-one -- order --> loading-one
    loading-one --> loading-zero
    debian --> loading-one
    npm-. prio .->lic-template
    cache-. prio .->npm

    %% The process is roughly the same for all the wrappers
    subgraph process [C API wrapper process]
        c-ergo[Finalize ergonomic API]
        c-unstable[Mark ergo bindings as unstable]
        c-stable(Stable release of C API)
        c-draft[Initial implementation]
        c-api[Review flex API]
        style c-api stroke:FireBrick
        c-safety[Review safety]
        style c-safety stroke:FireBrick
        c-zero[Publish 0.y.z]
        c-one[Publish 1.0]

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
    
    subgraph status [C API wrapper status]
        axstorage[Edge Storage API]
        style axstorage stroke:GoldenRod
        axevent[Event API]
        style axevent stroke:GoldenRod
        licensekey[License Key API]
        style licensekey stroke:GoldenRod
        larod[Machine Learning API]
        style larod stroke:GoldenRod
        mdb[Message Broker API]
        style mdb stroke:FireBrick
        axoverlay[Overlay API]
        bbox[Bounding Box API]
        style bbox stroke:GoldenRod
        axparam[Parameter API]
        axserial[Serial Port API]
        vdo[Video Capture API]
        
        axstorage-. prio .->mdb
        axevent-. prio .->mdb
        larod-. prio .->mdb
        axoverlay-. prio .->mdb
        axparam-. prio .->mdb
        axserial-. prio .->mdb
        vdo-. prio .->mdb
        bbox-. prio .->mdb
        %% Doing things in licensekey makes sense because it is a small API that employs both
        %% dynamic and static linking.
        mdb-->licensekey
        mdb-->c-stable
    end
    
    %% Encourage vertical layout
    legend ~~~ status ~~~ process
```