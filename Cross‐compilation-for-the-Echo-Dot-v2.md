This example presumes that you have already rooted your Echo Dot v2, and have access to `adb` tools to push files to it.

Building binaries to run on the Echo Dot v2 requires cross-compilation on a host, usually an x64 host with sufficient resources. Here are some tips on how to cross-compile programs.

The [Dockcross repository](https://github.com/dockcross/dockcross) has all the tools we need to cross-compile binaries for the Echo Dot v2. A small modification of their example, to get a "hello world" example running on the echo:

```
git clone https://github.com/dockcross/dockcross.git
cd dockcross
docker run --rm dockcross/linux-armv7l-musl > ./dockcross-linux-armv7l-musl
chmod +x ./dockcross-linux-armv7l-musl
./dockcross-linux-armv7-musl bash -c '$CC -static test/C/hello.c -o hello_arm'
```

The only changes from their example are using armv7l-musl, and including the -static flag on gcc just to make things easier.

Once that compiles, use `adb push` to push the resulting hello_arm binary to the device (/data/local/tmp seems to be a fine destination folder on the device). Then shell in and you can successfully run the hello world binary.

Next, in a folder that gets mapped into the dockcross container, unpack the dropbear source code from here: [https://matt.ucc.asn.au/dropbear/releases/dropbear-2022.83.tar.bz2](https://matt.ucc.asn.au/dropbear/releases/dropbear-2022.83.tar.bz2)

At this point it's easier just to shell into the dockcross container using `./dockcross-linux-armv7l-musl bash`. If you try to run `./configure` in the dropbear folder, it complains that you're not cross compiling. So use `./configure --host armv7l --enable-static`. This will get further. At some point, it will complain that zlib is not found. So let's fix that!

The "toolchain" that dockcross uses is called musl ([musl.cc](https://musl.cc/), which is a simple lightweight implementation of the libc API. It comes with pre-built binary zips, which is what dockcross pulls in to create the cross-compile environment. But if you're using a library that's not in there, you're out of luck. zlib is not in there.

I thought of just pulling libz.a/zlib.h from a debian package, but then I thought, if we're going to do this, let's do it right. Hopefully dropbear doesn't have any more dependencies, and we need to learn how to do this anyway. So, let's get zlib 1.3 from [https://www.zlib.net/zlib-1.3.tar.gz](https://www.zlib.net/zlib-1.3.tar.gz) and compile it for real. Download and unpack. Just ./configure and make. Now you have libz.a in arm format, zlib.h, and zconf.h.

For now, let's just manually make this library available in the cross-compilation environment. We will need to find a better way to manage this when there are many such libraries. Inside the dockcross container, the cross-compilation toolchain is in /usr/xcc. So just copy libz.a into /usr/xcc/armv7l-linux-musleabihf-cross/armv7l-linux-musleabihf/liband the two .h files into /usr/xcc/armv7l-linux-musleabihf-cross/armv7l-linux-musleabihf/include. Note these will get deleted when the container gets deleted, we need a more permanent solution (probably unzip them as part of the Dockerfile).

Go back to your dropbear folder. Now run `./configure --host armv7l  --enable-static` again and it will complete. make, and you'll get your dropbear binaries. adb push them to the device.

Some caveats:

* For now, we are creating statically linked binaries just because that's easier and doesn't involve managing shared libraries on the device yet. 
* `dropbear -h` prints out help, but just dropbear exits immediately - I haven't yet configured keys or figured out how to run it properly, so I don't know if it actually works.
* To run in the background we might need nohup - but that's included in busybox and the EchoCLI homeassistant.py pushes busybox to the device for exactly that same reason.