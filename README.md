# Low-Bit IIR Filter Banks for Embedded EEG Processing

> **Status: work in progress.** The study is ongoing. Code will be released here once it is
> complete and published.

This study looks at how far the arithmetic of an EEG filter-bank front end can be reduced so that
it runs on small microcontrollers. IIR band-pass filter banks of the kind used in motor-imagery
brain–computer interfaces are implemented with low-bit fixed-point/integer arithmetic, and their
numerical accuracy, classification performance and resource use on MCU boards are compared with
floating-point versions.

**Planned contents:** filter design and quantisation scripts, reference implementation, MCU
firmware and benchmarking code. No EEG data or results will be included.

Contact: [Mehmet Fatih Karakaş](https://github.com/karakasmf)
