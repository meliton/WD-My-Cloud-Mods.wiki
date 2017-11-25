## Explanation of what that means.

#### tldr; You can't `apt-get` packages. You'll need to recompile (cross-compile) them from the source. <br>
Well, you can `apt-get them`... but if you do, everything breaks since they're not built with 64K pages.