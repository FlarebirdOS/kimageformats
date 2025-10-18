pkgname=kimageformats
pkgver=6.19.0
pkgrel=1
pkgdesc="Image format plugins for Qt 6"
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
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'karchive'
    'libavif'
    'libheif'
    'libjxl'
    'libraw'
    'openjpeg'
    'openexr'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(fc825326aa6b8c1321947ff523d3d006eef4c65fde40f379c6900d06967fae1c)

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
        -D KIMAGEFORMATS_HEIF=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
