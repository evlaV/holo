# Maintainer: Felix Yan <felixonmars@archlinux.org>
# Maintainer: Antonio Rojas <arojas@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>

pkgname=libplasma
pkgver=6.8.2
_dirver=$(echo $pkgver | cut -d. -f1-3)
pkgrel=2
pkgdesc='Plasma library and runtime components'
arch=(x86_64)
url='https://kde.org/plasma-desktop/'
license=(LGPL-2.0-or-later)
depends=(glibc
         plasma-activities
         kcolorscheme
         kconfig
         kcoreaddons
         kglobalaccel
         kguiaddons
         ki18n
         kiconthemes
         kio
         kirigami
         knotifications
         kpackage
         ksvg
         kwidgetsaddons
         kwindowsystem
         libstdc++
         qt6-5compat
         qt6-base
         qt6-declarative
         wayland)
makedepends=(extra-cmake-modules
             kdoctools
             plasma-wayland-protocols
             wayland-protocols)
conflicts=(plasma-framework)
replaces=(plasma-framework)
groups=(plasma)
source=(https://download.kde.org/stable/plasma/$_dirver/$pkgname-$pkgver.tar.xz{,.sig}
        0001-stop-tooltip-timer-on-button-release.patch
        0002-close-irrelevant-tooltips-on-touch-press.patch)
sha256sums=('d63a270b5aaba6144c1ddd215d509ff3b350d3d7a0ac08e539d58a043b061b29'
            'SKIP'
            '8984a789bbfdfbbf404d861f02e684ba313639133e63290ef2f203e00b0d175c'
            '924b30a24fec6eaa49f3f4b457b65ee6c7ff8c67662311d5c3a16544eff268ef')
validpgpkeys=('E0A3EB202F8E57528E13E72FD7574483BB57B18D'  # Jonathan Esk-Riddell <jr@jriddell.org>
              '0AAC775BB6437A8D9AF7A3ACFE0784117FBCE11D'  # Bhushan Shah <bshah@kde.org>
              'D07BD8662C56CB291B316EB2F5675605C74E02CF'  # David Edmundson <davidedmundson@kde.org>
              '1FA881591C26B276D7A5518EEAAF29B42A678C20') # Marco Martin <notmart@gmail.com>

prepare() {
  patch -d "$pkgname-$pkgver" -Np1 -i "$srcdir/0001-stop-tooltip-timer-on-button-release.patch" # Drop in Plasma 6.9.x...
  patch -d "$pkgname-$pkgver" -Np1 -i "$srcdir/0002-close-irrelevant-tooltips-on-touch-press.patch" # Drop in Plasma 6.9.x...
}

build() {
  cmake -B build  -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
