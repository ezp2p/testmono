# testmono

A trial of what ezp2p looks like as one repository. It is a snapshot of each repository's `dev` branch (no history),
and nothing in the real repositories changed.

## Layout

```
apps/puddle    the desktop app and puddled
apps/pond      pondd, pondctl
apps/levee     leveed, leveectl
apps/lagoon    lagoond
apps/nimbus    design notes only, as today
libs/proto     libpuddle-proto: the protocol's bytes          (protocol/lib)
libs/common    platform, storage, pool                        (protocol/common)
libs/voice     the voice forwarder                            (protocol/voice)
libs/vectors   test vectors                                   (protocol/vectors)
docs/          the protocol document                          (protocol/README.md)
website/       the site and wiki
cmake/         third-party code, fetched once for everything
```

## Building

```sh
scripts/build.sh          # everything, with tests
scripts/build.sh levee    # just Levee (plus the libraries and the puddled its end-to-end test runs)
```

## What changes compared with today

- No submodules. A change to a library and to everything that uses it is one pull request.
- Drogon, libdatachannel and the Drogon patch are declared once instead of per repository.
- Pond's and Levee's end-to-end tests run against the `puddled` built from the same commit.
- CI builds only what a change can affect: a Levee fix builds Levee; a change in `libs/` builds everything.
- Each program releases on its own, by tag: `puddle/0.1.0`, `levee/0.0.3`. Versions don't have to move together.

## What the trial leaves out

- History. A real move would bring each repository's history in with `git filter-repo` or `git subtree`.
- Desktop, Android and Windows builds, container images and their packaging scripts. The Dockerfiles and scripts under
  `apps/` are copied as they are and still expect the old layout.
- Doco (only a README today) and the packaging repositories.
- Issues and open pull requests, which would need moving separately.
- In-app documentation links and file paths in comments still name the old repositories.
