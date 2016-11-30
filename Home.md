Tapped is a testing framework for PHP which is designed to be minimal and easy to use. It is designed to be competent out of the box and easily extensible for those other areas where "core" like behaviour is required. It leverages advances in PHP 7 to create a simple, clean interface for working in. It is based on [Test Anything Protocol](https://testanything.org/tap-version-13-specification.html).

This wiki covers the finer points in detail.


## Background

I've worked with many types of testing frameworks over the years - XUnit, XSpec, Cucumber, etc - but I've never used one which met my needs. After coming across [Tape](https://github.com/substack/tape), I found the closest fit to my ideal of what testing should be like. I searched across the PHP landscape but couldn't see anything comparable, so I wrote this.

The framework is designed to minimalistic, conventional and extensible. My hope is that this holistic system can find broader use and make someones development easier.