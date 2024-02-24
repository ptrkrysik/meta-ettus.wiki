First download [archive with FPGA images](https://ln5.sync.com/dl/fd4f56420/r3fhi8gp-5r2xty2b-ww47nahz-878y3avy).

Normally during yocto build FPGA images are downloaded from Ettus http server. I used a hack where I modified link to the file server and just changed names of the archives from x410 to x411.

So after downloading unpack the archive:

`tar -xf Images.tar.gz`

and do:
```
cd Images
python3 -m http.server 9900
```

Your own computer will start to serve the images with use of the simple HTTP server.

In another terminal run following commands (you need to have docker installed):
```
mkdir meta_ettus_builddir
cd meta_ettus_builddir
git clone https://github.com/ptrkrysik/meta-ettus

docker run --rm -it -w "$PWD" \
         --mount type=bind,source="$PWD",target="$PWD" \
         --net=host \
         --env "USER_ID=$(id -u)" \
         --env "GROUP_ID=$(id -g)" \
                ghcr.io/siemens/kas/kas:2.6 \
         ./meta-ettus/contrib/kas_build_imgs_package.sh x4xx v4.3.0.0
```

After everything completes the image will be stored in

`meta_ettus_builddir/build/tmp-glibc/deploy/images/ni-titanium-rev1-mender`

directory.

Building your own bitstreams for x411 is easy (provided you have Vivado 2021.1 + AR76780 patch installed in `/tools` directory and that you have the required license, which you should have i.e. with your ZCU111). You do:
```
cd uhd/fpga/usrp3/top/x400/
. setup_env.sh
make X411_X4_200
```
