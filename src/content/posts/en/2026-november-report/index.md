---
published: 2026-12-04
title: "Contribution report for November 2026"
tags: ["report"]
description: "A look at @JohnTitor's open source work in November 2026, including the release of notify v9.0.0 and the addition of bidirectional maps to rust-phf."
category: "report"
image: ""
draft: false
lang: "en"
---

## November activity

- 193 commits authored.
- 62 pull requests opened.
- 96 pull request reviews submitted.
- 1 issue opened.

You can find the individual PRs and issues in [my GitHub activity for November](https://github.com/JohnTitor?tab=overview&from=2026-11-01&to=2026-11-30).

## Contributions by project

### notify

On November 21, ten months after the first release candidate, I released [notify v9.0.0](https://github.com/notify-rs/notify/releases/tag/notify-9.0.0).
I also released version 0.8.0 of both `notify-debouncer-mini` and `notify-debouncer-full`.
The [release announcement](/en/posts/notify-v9/) covers the API changes and includes examples of how to migrate from v8.

This release was one of my biggest open source efforts this year. I spent a lot of time revisiting earlier decisions during the RC cycle.
Judging by the numbers on [crates.io](https://crates.io/crates/notify), v9 is gradually catching on. That's really nice to see.

I sometimes wonder if people will eventually move away from crates like notify in favor of forks or their own implementations.
I don't know how that'll play out, but as long as people are using notify, I'll do my best to maintain it.

### Rust

The PR I opened in September was merged, adding [`#[lint::c_buffer_length(pointer, length)]`](https://github.com/rust-lang/rust/pull/162565) to rustc.
You can use this attribute to pair a parameter that points to a buffer with the one that specifies its length.
rustc then checks that the first is a raw pointer and the second is an integer.
We ended up taking a slightly different approach from the one I started with. Thanks to the other maintainers for all their help along the way!
I also opened a follow-up PR to [make error messages point to the relevant parameter declaration](https://github.com/rust-lang/rust/pull/166689).

For libc, I opened two PRs.

- [Add a binding for `tzset()` on Unix](https://github.com/rust-lang/libc/pull/5792)
- [Make the musl toolchain we use in CI accept `-static-pie`](https://github.com/rust-lang/libc/pull/5779)

The second one was particularly tricky. I spent a lot of time figuring out why musl libc wouldn't recognize the flag.
As far as I can tell, there's still no fix upstream, so I'd like to take a closer look and see if I can fix it there too.

I reviewed 41 PRs on rust-lang/libc and 26 on rust-lang/rust.

### rust-phf

With notify v9 out the door, I'm thinking about the next major release of phf.

I started by [replacing SipHash with a custom hash function that produces the same hash on every architecture](https://github.com/rust-phf/rust-phf/pull/480).
I looked at quite a few hashing crates, but none met all of phf's requirements.
I wanted something faster than SipHash, but speed was only part of it.
For a given input, phf needs to generate exactly the same table on every architecture.
That table should only change if we change the hash function itself.
So I wrote my own, borrowing the parts I liked best from several existing hash functions.

Generating large tables with CHD had gotten slower, so I changed the order in which the generator looks for free slots.
In a benchmark with four million `u64` keys, that [cut table generation time from 108.6 seconds to 1.0 second](https://github.com/rust-phf/rust-phf/pull/483). A big win!

I also added [`phf_bimap!`](https://github.com/rust-phf/rust-phf/pull/487) for defining static bidirectional maps. Each key maps to exactly one value and vice versa.
For example, write `404 => "Not Found"` once in a table of HTTP status codes and you can look up the reason phrase by code or the code by reason phrase.

I haven't had much time for phf lately, though. There's still some follow-up work on notify, so I've been focusing on that.
I'll get back to phf once things settle down.

### Other projects

- For mach2, I opened a PR to [update the bindings and CI for Apple's 27.2 SDKs](https://github.com/JohnTitor/mach2/pull/101).
- For syn, I proposed [adding support for parsing the new `k#` syntax in built-in expressions and types](https://github.com/dtolnay/syn/pull/2092).
- I reported [a bug in Open Collective that swapped the payer and payee in the subject lines of expense invitation emails](https://github.com/opencollective/opencollective/issues/9130).

## Support my work

If you've found my open source work useful in your personal or professional projects, I'd appreciate your support through [GitHub Sponsors](https://github.com/sponsors/JohnTitor).
