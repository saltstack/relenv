0.24.6
======

* Update krb5 to 1.22.5
* Update perl to 5.42.3.2


0.24.5
======

* Add support for Python 3.15.  Ships 3.15.0 - 3.15.3.  See #358 for
  the full matrix, PGO workaround, Sigstore verification (CPython
  dropped GPG signing from 3.14 onward, PEP 761), and the per-package
  xfail list for third-party deps that haven't published cp315 wheels
  yet (M2Crypto, pyzmq 23/25, cryptography 39/40/42, pip 24.2).
* Update krb5 to 1.22.4


0.24.4
======

* Pin ``ppbt`` floor to ``>=0.2.3`` across all ``[toolchain]`` /
  ``[toolchain-cross-*]`` extras.  Picks up the patchelf 0.18.0 ->
  0.19.3 bump shipped in ppbt 0.2.3 (``ppbt`` + both cross packages),
  which fixes NixOS/patchelf#446 -- ``--set-rpath`` on an ELF with a
  large symbol table and a writable ``.dynamic`` could append a new
  ``PT_LOAD`` whose virtual address didn't satisfy
  ``(VirtAddr - Offset) % Align == 0``; glibc 2.34+ (Rocky Linux 9,
  Photon OS 4, Amazon Linux 2) rejected such ELFs at load time with
  ``ELF load command address/offset not properly aligned``.  Observed
  downstream on pyzmq's ``_zmq.so`` (bundled libzmq + libsodium,
  writable ``.dynamic`` from CPython 3.14's sysconfig
  ``-Wl,-z,relro``) in salt's 3008.x onedir builds.


0.24.3
======

* Update python 3.14 to 3.14.11
* Update sqlite to 3.55.0.0


0.24.2
======

* Update openssl to 3.5.10 (security).  Fixes 10 Low-severity CVEs:
  CVE-2026-35190 (TLS 1.3 key-share OOB read with Suite B),
  CVE-2026-84785 (unbounded QUIC out-of-order fragment reassembly),
  CVE-2026-84786 (NULL deref in non-SMTP DANE clients),
  CVE-2026-88822 (uninitialized stack data in QUIC peer detection),
  CVE-2026-88823 (AES-GCM-SIV AAD forgery after zero-length AAD update),
  CVE-2026-95691 (use-after-free on retransmitted QUIC CRYPTO frames),
  CVE-2026-95692 (OOB read + bad IV in AES-GCM-SIV),
  CVE-2026-107493 (use-after-free in ``PEM_X509_INFO_read_bio_ex``),
  CVE-2026-107494 (unbounded QUIC ``RETIRE_CONNECTION_ID`` queue), and
  CVE-2026-107496 (infinite loop in ``CMS_encrypt`` with EC group order 1).
* Update libffi to 3.8.3 (security, supersedes the 3.8.2 fixes).  Hardens
  the static trampoline and dual-mapped closure allocators against file
  substitution, descriptor reuse, fork, exec, and unbounded growth
  (GHSA-26w4-x7cp-hqrf, GHSA-c53h-r358-jq5p, GHSA-crmr-jj5p-g9m9,
  GHSA-jcw7-j6f7-7f6c, GHSA-jrcv-gw2r-69p2, GHSA-p4qf-9qp5-wr7m,
  GHSA-vxrh-9x7w-f873, GHSA-x484-2v5q-wpf4); rejects deeply-nested and
  degenerate aggregates in ``ffi_prep_cif`` and the raw API
  (GHSA-rg7h-586f-j3jq, GHSA-r9g2-p4xg-w9rm, GHSA-jv63-53jg-w9c4,
  GHSA-93cv-5wh7-x97j, GHSA-8m94-mxq7-rgvq); stops leaking stale stack
  bytes into struct results via unused argument registers
  (GHSA-vw6q-85pv-vhgp); plus architecture-specific memory-safety and
  calling-convention fixes on x86, AArch64/ARM, PowerPC, MIPS, SPARC,
  RISC-V, LoongArch, Darwin, and AIX.
* Update xz to 5.8.5 (security).  Fixes GHSA-vhhh-g38j-pr8q, a
  data-corruption bug in the LZMA2 encoder; if triggered with a dictionary
  size below 64 KiB, the encoder may read a few bytes before the start of
  an array.  Found via code analysis, no in-the-wild reports.


0.24.1
======

* Update expat to 2.11.0 (security).  Fixes CVE-2026-124317 (overread in the
  unknown-encoding decoder; only affects callers of
  ``XML_SetUnknownEncodingHandler``), CVE-2026-128241 (symlink attack in the
  ``xmlwf -d <directory>`` CLI mode), and CVE-2026-134703 (malformed UTF-16
  ending in isolated high surrogates can reach character-data / default
  handlers; same family as CVE-2026-93990 / CVE-2022-25235).


0.24.0
======

* Fix ``python -m venv`` end-to-end inside relenv environments on Windows (gh-334, gh-161).
  CPython 3.13 moved ``venvlauncher.exe`` / ``venvwlauncher.exe``; relenv now copies
  them to the new path, and venvs created by ``python -m venv`` get a ``relenv.pth``
  dropped in via a monkey-patched ``venv.EnvBuilder.post_setup`` so the relenv
  runtime bootstraps inside them.
* Fix ``pip freeze`` showing a ``file://`` URL for relenv instead of its version
  (gh-336).  The PEP 610 ``direct_url.json`` written during finalize is now stripped
  so the installed dist-info records a normal version install.
* Fix ``relenv relocate`` stripping RPATH on cross-compiled builds (gh-37).  The old
  code shelled out to the host ``ldd`` to resolve ``DT_NEEDED`` entries, which fails
  on foreign-arch ELFs; relocate now parses the dynamic section via ``readelf -d``
  from the target toolchain, which is arch-agnostic.
* Route ``get_toolchain()`` through ``ppbt.archive_for(triplet)`` so cross-arch
  requests pick the matching tarball out of a sibling ``ppbt-cross-<triplet>`` PyPI
  package instead of silently extracting the host tarball.  New extras
  ``toolchain-cross-aarch64-linux-gnu``, ``toolchain-cross-x86_64-linux-gnu``, and
  ``toolchain-cross-all`` forward to ``ppbt[cross-*]``.  Requires ppbt >= 0.2.0.
* Document the ``relenv.runtime`` bootstrap pipeline (gh-154).
* Auto-merge release PRs on approval rather than waiting for a separate CI
  completion event.


0.23.2
======

* Update libffi to 3.8.1


0.23.1
======

* Update krb5 to 1.22.3


0.23.0
======

* Add native Windows arm64 build and verify support (#328)


0.22.32
=======

* Update python 3.11 to 3.11.18
* Update python 3.12 to 3.12.16
* Update python 3.13 to 3.13.18
* Update python 3.14 to 3.14.10
* Update expat to 2.10.0


0.22.31
=======

* Update sqlite to 3.54.1.0


0.22.30
=======

* Update sqlite to 3.54.0.0


0.22.29
=======

* Update expat to 2.9.0


0.22.28
=======

* Update python 3.10 to 3.10.22
* Update python 3.11 to 3.11.17
* Update python 3.12 to 3.12.15
* Update python 3.13 to 3.13.16
* Update python 3.14 to 3.14.8


0.22.27
=======

* Update expat to 2.8.5
* Update openssl to 3.5.9
* Update tirpc to 1.3.8
* Update xz to 5.8.4


0.22.26
=======

* Update expat to 2.8.4


0.22.25
=======

* Fix 2^n slowdown in wrap_sysconfig by making it idempotent - #321


0.22.24
=======

* Update openssl to 3.5.8


0.22.23
=======

* Update perl to 5.42.3.1


0.22.22
=======

* Update python 3.10 to 3.10.21
* Update python 3.11 to 3.11.16
* Update python 3.12 to 3.12.14


0.22.21
=======

* Update expat to 2.8.3


0.22.20
=======

* Update python 3.13 to 3.13.15


0.22.19
=======

* Update python 3.14 to 3.14.7
* Update libffi to 3.8.0


0.22.18
=======

* Update libffi to 3.7.1
* Update sqlite to 3.53.4.0


0.22.17
=======

* Update nasm to 3.02


0.22.16
=======

* Update expat to 2.8.2
* Update libffi to 3.6.0
* Update sqlite to 3.53.3.0


0.22.15
=======

* Patch bundled Lib/ssl.py on Windows Python 3.10 / 3.11 to work around
  cpython#104135.  The pre-fix _load_windows_store_certs concatenated
  every Windows root-store certificate and handed the blob to OpenSSL,
  which (3.5.x) rejects the lot on a single ASN.1-malformed cert with
  [ASN1: NOT_ENOUGH_DATA] — breaking pip-over-HTTPS and any other TLS
  use inside an onedir.  Upstream merged an iterate-and-skip rewrite
  for Python 3.12+ but never backported it; relenv now applies the same
  rewrite at build time.  Self-disables on Python 3.12+ and on
  non-Windows.


0.22.14
=======

* Update python 3.13 to 3.13.14
* Update python 3.14 to 3.14.6


0.22.13
=======

* Update openssl to 3.5.7


0.22.12
=======

* Update sqlite to 3.53.2.0


0.22.11
=======

* Update python 3.14 to 3.14.5
* Update sqlite to 3.53.1.0 (CVE-2025-70873)
* Update expat to 2.8.1 (CVE-2026-41080 and CVE-2026-45186)
* Add --check flag to versions command for dry run.


0.22.10
=======

* Add python 3.14 builds.

0.22.10
=======

* Add python 3.14 builds.


0.22.9
======

* Fix pyconfig.h include for python >= 3.13 for Windows builds.


0.22.8
======

* Python 3.13.13
  - CVE-2026-3479: Improper resource argument validation in pkgutil.get_data()
  - CVE-2026-2297: Incorrectly handled hook in FileLoader
  - CVE-2025-13462: Incorrect parsing of TarInfo with GNU long name
  - CVE-2025-27607: RCE in python-json-logger dependency
* Perl 5.42.2.1
  - CVE-2026-4176: Memory corruption in Compress::Raw::Zlib core module
  - CVE-2026-3381 / CVE-2026-27171: zlib vulnerabilities within compression capabilities
* OpenSSL 3.5.6
  - CVE-2026-31790: Leakage from uninitialized memory in RSA KEM RSASVE
  - CVE-2026-2673: Loss of key agreement group tuple structure
  - CVE-2026-28387: Potential use-after-free in DANE client code
  - CVE-2026-28388: DoS via NULL pointer dereference in delta CRL processing
  - CVE-2026-31789: Heap buffer overflow in hexadecimal conversion
  - CVE-2026-28389 / CVE-2026-28390: NULL pointer dereferences in CMS processing
* SQLite 3.53.0.0
  - CVE-2025-6965: High-severity memory corruption flaw in aggregate terms


0.22.7
======

* Upgread Python Versions 3.12.13, 3.11.15, 3.10.20
  - CVE-2024-6923: Header injection in email module
  - CVE-2026-24515, CVE-2026-25210, CVE-2025-59375: XML memory amplification and libexpat vulnerabilities


0.22.6
======

* SQLite 3.51.3.0
  - CVE-2025-70873: Heap memory disclosure in zipfile extension
  - CVE-2025-7709: Integer overflow in FTS5 extension
  - Fixes WAL-reset bug preventing database corruption
* XZ Utils 5.8.3
  - CVE-2026-34743: Buffer overflow in lzma_index_append()
* Expat 2.7.5
  - CVE-2026-32776: NULL pointer dereference in external parameter entities
  - CVE-2026-32777: Infinite loop in entityValueProcessor
  - CVE-2026-32778: NULL pointer dereference during OOM recovery


0.22.5
======

* Pin openssl to lts release 3.5.x


0.22.4
======

* Added support for CPython 3.13.12.
* Implemented OpenSSL 3.6.1 source builds via MSVC (nmake) to replace unreliable pre-built binary dependencies.
* Added architecture isolation for Windows externals (mapping x86 to win32) to satisfy CPython's MSBuild expectations and prevent include path collisions.
* Automated discovery and management of Strawberry Perl (v5.42.0.1) and NASM (v3.01) for Windows builds.
* Added version detection for MPDecimal (v4.0.1).
* Migrated zlib source to GitHub releases and updated to v1.3.2.
* Forced UTF-8 encoding in pre-commit hooks to prevent crashes on Windows systems.
* Updated openssl.props patching to ensure correct DLL suffixes (-3 vs -3-x64) based on the target architecture.
* Security: Addressed CVE-2026-22184 and 7ASecurity audit findings in zlib (v1.3.2).
* Resolved Windows link failures by ensuring applink.c is correctly placed in the include directory.


0.22.3
======

* Fix regression where we tried to call readelf when no RELENV_BUILDENV environment exists
* Prefer readelf and patchelf from ppbt if exists
* Upgrade OpenSSL to 3.6.1
* Upgrade SQLite to 3.51.2.0
* Upgrade XZ to 5.8.2
* Upgrade ncurses to6.6
* Upgrade expat to2.7.4


0.22.2
======

* Remove RPATH from shared libraries that do not link to any other libraries in
  our environment.
* Ensure we always return a proper and consistang default python version for
  create, fetch, build commands.


0.22.1
======

* Fix RELENV_DATA environment variable regression (commit 19c7050)
* Fix 3.13 sysconfig (commit 209ad7e)
* Update Python versions: 3.13.11, 3.13.10, 3.13.9, 3.9.25 (commit dc8a37f)
* Update dependencies: sqlite 3.51.1.0, libxcrypt 4.5.2 (commit dc8a37f)
* Fix failing unit tests (commit 0e36899)


0.22.0
======

* Minor Version Support for relenv create (commit 3582abc)
* Dependency Version Management (commit 7965c3b)
* Full mypy --strict Compliance (commits 6f78084, d6f2edb, f95c43c, c3934e4, 592b9de)
* Build UI Improvements (commit 567ce62)
* Updated expat for all Python versions (commit 7620fec)
* Ensure python-versions.json is shipped in whl file


0.21.2
======

* We refresh the ensurepip bundle during every build so new runtimes ship with pip 25.2 and setuptools 80.9.0.
* Windows builds now pull newer SQLite (3.50.4.0) and XZ (5.6.2) sources, copy in a missing XZ config file, and tweak SBOM metadata; the libexpat update is prepared but only runs on older maintenance releases.
* Our downloader helpers log more clearly, know about more archive formats, and retry cleanly on transient errors.
* pip’s changing install API is handled by runtime wrappers that adapt to all of the current signatures.
* Linux verification tests install pip 25.2/25.3 before building setuptools to make sure that flow keeps working.


0.21.1
======

* Fix issue determinion micro version from minor


0.21.0
======

* Update to recent python versions: 3.12.12, 3.11.14, 3.10.19 and 3.9.24.


0.20.10
=======

* Fix github release pipeline.


0.20.9
======

* Fix github release pipeline.


0.20.8
======

* Fix github release pipeline.


0.20.7
======

* Update LZMA to 5.8.2 (#240)
* Update ncurses to 6.5 (#242)
* Update openssl to 3.5.4 (#245)
* Fix shebang creating to work with pip >=25.2 (#247)
* Fix python source hash checking (#249)


0.20.6
======

* Revert relenv's cargo home from temp directory back to relenv's data
  directory.
* Update Openssl FIPS module to 3.1.2


0.20.5
======

* Update gdbm from 1.25 to 1.26
* Update libffi from 3.5.1 to 3.5.2
* Update readline from 8.2.13 to 8.3
* Update sqlite from 3.50.2 to 3.50.4


0.20.4
======

* Fix relenv fetch default version
* Remove repo.saltproject.io from fetch locations


0.20.3
======

* Ensure relenv data directory always exists


0.20.2
======

* Extract ppbt toolchain to relenv data directory so it can be re-used accross
  environments.


0.20.1
======

* Fix rogue print statment.


0.20.0
======

* Use ppbt python package for toolchain. The relenv toolchain command has been
  deprecated. Please pip install relenv[toolchain] instead.
* Ensure we do not link to /usr/local when building macos builds
* Verify pip installations do not link to /usr/local on macos


0.19.4
======

* Upgrade sqlite to address CVE-2025-29087
* Update sqlite to 3500200
* Update libffi to 3.5.1
* Update python 3.13 to 3.13.5


0.19.3
======

* Upgrade sqlite to address CVE-2025-29087
* Fix editable pip (pip -e) installation


0.19.2
======

* Remove static libraries from lib directory


0.19.1
======

* Remove ppbt from install requirements.


0.19.0
======

* Update python 3.10 to 3.10.17:
  https://www.python.org/downloads/release/python-31017/
* Update python 3.13 to 3.13.3
* Update libxcrypt to 4.4.38
* Update libffi to 3.4.8
* Update gdbm to 1.25
* Include libstdc++ in relenv lib
* Update environment with buildenv when RELENV_BUILDENV environment is set.
* Include libstdc++ in relenv's lib directory instead of passing
  -static-libstdc++
* Clean up duplicate options in sysconfig data.
* Work with setuptools >= 72.2.0
* Default to positition indipendent code gen
* Add --download-only option to build


0.18.2
======

* Invalid release should have been 0.19.0


0.18.1
======

* Update openssl to 3.2.4
* Update libffi to 3.4.7
* Update python 3.10 to 3.10.16
* Update python 3.11 to 3.11.11
* Update python 3.12 to 3.12.19
* Update python 3.13 to 3.13.2
* Fix zlib download mirrors for toolchain builds
* Fix missing `_toolchain` and `_scripts` directory


0.18.0
======

* Relenv no longer relies on legacy infurstrucutre for ci/cd
* Relenv python builds are no stored and downloaded from github rather than
  legacy infurstructure


0.17.4
======

* Add python 3.13.0
* Update python 3.12 to 3.13.7


0.17.3
======

* Upgrade python versions: 3.10.15, 3.11.10, 3.12.5


0.17.2
======

* Fix github release publishing in workflows


0.17.1
======

* Upgrade openssl to 3.2.3
* Add enable md2 flag to openssl compilation
* Fix pip install --target with pip version 24.2


0.17.0
======

* Upgrade python 3.11 to 3.11.9
* Upgrade python 3.12 to 3.12.4
* Upgrade openssl to 3.2.2
* Upgrade XZ to 5.6.2
* Upgrade SQLite to 3460000
* Use sha1 for download checksums intead of md5


0.16.1
======

* Fix pip build requirements install when used with --target
* Fix docs builds


0.16.0
======

* Upgrade Python 3.10 to 3.10.14
* Upgrade Python 3.11 to 3.11.8
* Upgrade dependencies: openssl, sqlite, libffi and  zlib.
* Add python 3.12.2
* Add `--no-pretty` option to build command to allow build output to stdout.
* Add '--log-level' option to build command.
* Minor test improvements.


0.15.1
======

* Fix debugpy support.


0.15.0
======

* Upgrade openssl to 3.1.5
* Upgrade python 3.11 to 3.11.7
* Fix pip installation of namespaced packages when using --target
* Fix path sanitization when relenv is in symlinked directory


0.14.2
======

* Fix pipeline to upload arm builsds for macos.


0.14.1
======

* Fix packaging version wart.


0.14.0
======

* Update python 3.11 to 3.11.6
* Update openssl to address CVE-2023-5363.
* Update sqlite
* Fix bug in openssl setup when openssl binary can't be found.
* Add programatic access to buildenv
* Fix buildenv's path to toolchain's sysroot
* Add M1 mac support.


0.13.12
=======

* Update openssl (CVE-2023-4807) and sqlite to newest versions.


0.13.11
=======

* Add regression test for system fips module usage
* Fix fips module usage on photon os.


0.13.10
=======

* Add a build-id for downstream rpm packaging


0.13.9
======

* Revert with-dbg flag on python builds.


0.13.8
======

* Fix wart in python-config's shebang cuasing syntax error.


0.13.7
======

* Load relenv's openssl legacy provider before setting modules dir to system
  location for the system's fips provider.


0.13.6
======

* Do not set openssl modules directory on windows since were still on 1.1.x
* Fix load module deprecations warnings
* Ignore load module imporet warnings for now


0.13.5
======

* Bump to Python 3.10.13 and 3.11.5 due to CVE-2023-40217 and CVE-2023-41105
* Include debug symbols to enable gdb debugging
* Set openssl module locations via c api rather than environment variable
* Default to the system's openssl modules directory
* Bump dependency versions


0.13.4
======

* Fix pip installing multiple packages with scripts to a target directory
* Finish bootstrap before importing hashlib so our openssl modules will be found.


0.13.3
======

* Upgrade openssl to 3.1.2


0.13.2
======

* Always use relenv's openssl modules directory


0.13.1
======

* Determine openssl modules directory at runtime


0.13.0
======

* Tests and fixes for installing m2crypto
* Fix pipelines to upload to repo.saltstack.io
* Ship with openssl 3.1.1 on linux and darwin for FIPS compatability
* Update openssl and python minior version to address CVEs


0.12.3
======

* Preserve ignore installed option when using pip with a target.


0.12.2
======

* Fix path comparison bug on win32


0.12.1
======

* Be more robust when getting system python config


0.12.0
======

* Add support building on M1 mac
* Fix wart in relenv create's help message
* Look in path for system python
* Provide sane defaults for pip when no system python is found
* Fix shebangs when using pip --target to install packages
* Fix uninstalling packages installed with pip --target


0.11.2
======

* Fetch files from repo.saltproject.io first.


0.11.1
======

* Import all relenv modules using a reletive path when relenv.runtime is
  imported.


0.11.0
======

* Use a pth file instead of sitecustomize for relenv runtime
* Fix errors in documentation
* Default to using system libraries, act more like virtualenv
* Source relenv buildenv instead of eval
* Upgrade XZ and SQLite
* Upgrade minor python versions (3.10.11 and 3.11.3)


0.10.1
======

* Fix bug in runtime.bootstrap on linux when no toolchain exists


0.10.0
======

* Add buildenv to support building of additional libraries
* Add check to support installation of additional libraries
* Add examples of building libgit2, open-ldap and libcurl


0.9.0
=====

* Add support for rust c extensions
* Add sys.RELENV attribute to runtime bootstrap
* Fix ImportWarning thrown by RelenvImporter
* Refactor RelenvImporter


0.8.2
=====

* Fix SHEBANG when installing scripts to root


0.8.1
=====

* Fix bug in crypt module's rpath


0.8.0
=====

* Better fix for rpaths of pip installed C extensions
* Fetch current version not 'latest'
* Add libxcrypt to linux builds
* Shellcheck script shebangs


0.7.0
=====

* Update to python 3.10.10
* Remove C-python test suite from build
* Fix rpath on pip installed C moudles


0.6.0
=====

* Add python 3.11.2
* Upgrade linux python depenencies
* Add version check script


0.5.0
=====

* Add '--version' option to cli
* Support symlinks on OSes without coreutils installed


0.4.10
======

* Update windows python to 3.10.x


0.4.9
=====

* Make shebangs in Python's modules relative.


0.4.8
=====

* Statically link aarch64 toolchains for portability


0.4.7
=====

* Wrap build_ext finalize_options method to add relenv include directory
* Add tests that installs m2crypto on linux


0.4.6
=====

* Script shebangs now work when symlinked


0.4.5
=====

* Build newest python release
* Do not define SSL_CERT_FILE when file does not exit
* Only define ssl environment variables if not already set


0.4.4
=====

* Fix scripts relative to launcher_dir on windows using RELENV_PIP_DIR
* Add flake8 for linting


0.4.3
=====

* Fix arch flag when fetching builds
* Cleanup changelog syntax
* Add test for virtual environments based on relenv environments


0.4.2
=====

* General code clean up based on pylint results
* Fix virtualenvs created from relenvs
* The fetch and toolchain always show download urls and destinations
* Fix oldest supported Mac OS version (10.5)
* Docs improvements


0.4.1
=====

* Work around issue on Mac where Python is linking to /usr/local
  [Issue #46](https://github.com/saltstack/relative-environment-for-python/issues/46)


0.4.0
=====

* Fix issue where relenv runtime was being imported from user site packages
* Added test to install salt with USE_STATIC_PACAKGES environment set
* Switch CI/CD to use saltstack hosted runners
* General code cleanup


0.3.0
=====

* The toolchain command defaults to the build box architecture
* Build macos on catalinia for now


0.2.1
=====

* Fix 'RELENV_PIP_DIR' environment variable on python <= 3.10 (Windows)


0.2.0
=====

* Skip downloads that exist and are valid.
* Inlude changelog in documentation.
* Better help when no sub-command given.
* Add some debuging or relocate module.


0.1.0
=====

* Multiple fixes for cross compilation support.


0.0.3
=====

* Build pipeline improvements.


0.0.2
=====

* Fetch defaults to the latest version of pre-built Python build.
* Build and test pipeline improvements
* Add package description


0.0.1
=====

* Initial release of Relenv. Build relocatable python builds for Linux, Macos and Windows.
