pkgname=libwacom
pkgver=2.16.1
pkgrel=1
pkgdesc="Library to identify Wacom tablets and their features"
arch=('x86_64')
url="https://github.com/linuxwacom/libwacom/wiki"
license=('MIT')
depends=(
    'glib2'
    'glibc'
    'libevdev'
    'libgudev'
)
makedepends=(
    'libxml2'
    'meson'
)
source=(https://github.com/linuxwacom/libwacom/releases/download/${pkgname}-${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(0f9bc90babad92b2c4c6571b53af3aee065f437cce01c06c860599e1a10680aa)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D tests=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}

