Why would you want to do that?

You'll need
* curl from https://curl.haxx.se/ - build from source following the instructions in winbuild
* Boost libraries from www.boost.org

By default, cmake wants to use dynamic boost libs, but by default, boost bootstrap builds static libs only.
So you need to set Boost_USE_STATIC_LIBS=ON in addition to BOOST_ROOT in cmake.