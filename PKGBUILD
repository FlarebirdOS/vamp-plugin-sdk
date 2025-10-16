pkgname=vamp-plugin-sdk
pkgver=2.10
pkgrel=1
pkgdesc="The Vamp audio analysis plug-in system"
arch=('x86_64')
url="https://www.vamp-plugins.org/"
license=(
    'MIT'
    'BSD-3-Clause'
)
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=('libsndfile')
source=(https://github.com/vamp-plugins/vamp-plugin-sdk/archive/${pkgname}-v${pkgver}/${pkgname}-${pkgname}-v${pkgver}.tar.gz)
sha256sums=(b552bc91817294c7f90ea07d70938642ebf15d5e3bafc81cf7d55efab9995399)

build() {
    cd ${pkgname}-${pkgname}-v${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgname}-v${pkgver}

    make DESTDIR=${pkgdir} install
}
