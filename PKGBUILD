pkgname=qqc2-desktop-style
pkgver=6.19.0
pkgrel=1
pkgdesc="A style for Qt Quick Controls 2 to make it follow your desktop theme"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'kcolorscheme'
    'kconfig'
    'kiconthemes'
    'kirigami'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'sonnet'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(68f9b93f6e8b0fba244f022d8367ef4735422be746e6752764ab3887e05f8535)

build() {
    cd ${pkgname}-${pkgver}

local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
