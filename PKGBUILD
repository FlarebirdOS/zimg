pkgname=zimg
pkgver=3.0.5
pkgrel=1
pkgdesc="Scaling, colorspace conversion, and dithering library"
arch=('x86_64')
url="https://github.com/sekrit-twc/zimg"
license=('WTFPL')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=('git')
options=('!emptydirs')
source=(git+ssh://git@github.com/sekrit-twc/zimg.git#tag=e5b0de6bebbcbc66732ed5afaafef6b2c7dfef87)
sha256sums=(df30dd002f12e50008ba798279c41e424f1010ba2d0a649dbcad49d7f481837e)

pkgver() {
    cd ${pkgname}

    git describe --tags | sed 's/^release-//'
}

prepare() {
    cd ${pkgname}

    ./autogen.sh
}

build() {
    cd ${pkgname}

    local configure_args=(
        --enable-x86simd
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
