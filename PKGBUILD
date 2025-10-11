pkgname=nss
pkgver=3.117
pkgrel=2
pkgdesc="Network Security Services"
arch=('x86_64')
url="https://developer.mozilla.org/en-US/docs/Mozilla/Projects/NSS"
license=('MPL-2.0')
depends=(
    'bash'
    'glibc'
    'nspr'
    'p11-kit'
    'sqlite'
    'zlib'
)
source=(https://archive.mozilla.org/pub/security/nss/releases/NSS_${pkgver//./_}_RTM/src/${pkgname}-${pkgver}.tar.gz
    https://www.linuxfromscratch.org/patches/downloads/nss/nss-standalone-1.patch)
sha256sums=(5786b523a2f2e9295ed10d711960d2e33cd620bb80d6288443eda43553a51996
    87bb1af0b11fd41311b9899187f6e4b3fca9940651123c7bc836ec7497d2da84)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/nss-standalone-1.patch
}

build() {
    cd ${pkgname}-${pkgver}/nss

    export CC=${CHOST}-gcc
    export CXX=${CHOST}-g++

    make BUILD_OPT=1                         \
         NSPR_INCLUDE_DIR=/usr/include/nspr  \
         NSPR_LIB_DIR=/usr/lib64             \
         USE_SYSTEM_ZLIB=1                   \
         ZLIB_LIBS=-lz                       \
         NSS_ENABLE_WERROR=0                 \
         USE_64=1                            \
         NSS_USE_SYSTEM_SQLITE=1             \
         NSS_DISABLE_GTESTS=1

}

package() {
    cd ${pkgname}-${pkgver}/dist

    install -vdm755 ${pkgdir}/usr/{bin,include/nss,lib64/pkgconfig}

    install -v -m755 Linux*/lib/*.so              ${pkgdir}/usr/lib64
    install -v -m644 Linux*/lib/{*.chk,libcrmf.a} ${pkgdir}/usr/lib64

    cp -v -RL {public,private}/nss/*              ${pkgdir}/usr/include/nss

    install -v -m755 Linux*/bin/{certutil,nss-config,pk12util} ${pkgdir}/usr/bin

    install -v -m644 Linux*/lib/pkgconfig/nss.pc  ${pkgdir}/usr/lib64/pkgconfig
}
