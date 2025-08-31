pkgname=autoconf-archive
pkgver=2024.10.16
pkgrel=1
pkgdesc="A collection of freely re-usable Autoconf macros"
arch=('x86_64')
url="https://www.gnu.org/software/autoconf-archive"
license=('GPL-3.0-or-later WITH Autoconf-exception-3.0')
depends=('autoconf')
source=(https://ftp.gnu.org/gnu/autoconf-archive/${pkgname}-${pkgver}.tar.xz)
sha256sums=(7bcd5d001916f3a50ed7436f4f700e3d2b1bade3ed803219c592d62502a57363)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
