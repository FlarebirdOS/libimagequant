pkgname=libimagequant
pkgver=4.4.0
pkgrel=1
pkgdesc="Library for high-quality conversion of RGBA images to 8-bit indexed-color (palette) images"
arch=('x86_64')
url="https://pngquant.org/lib/"
license=('GPL-3.0-or-later')
depends=('gcc-libs')
makedepends=(
    'rust'
    'cargo-c'
)
source=(https://github.com/ImageOptim/libimagequant/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(22f90ad2ba87fe44d8156862798491bf056034f031a9b8b95d720669047ede20)

build() {
    cd ${pkgname}-${pkgver}/imagequant-sys

    cargo cbuild --release --prefix=/usr --libdir=/usr/lib64
}

package() {
    cd ${pkgname}-${pkgver}/imagequant-sys

    cargo cinstall --destdir=${pkgdir} --prefix=/usr --libdir=/usr/lib64 --release
}
