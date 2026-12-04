# Maintainer: Antonio Rojas <arojas@archlinux.org>

pkgname=xdg-desktop-portal-kde
pkgver=6.8.2
_dirver=$(echo $pkgver | cut -d. -f1-3)
pkgrel=1.2
pkgdesc='A backend implementation for xdg-desktop-portal using Qt/KF5'
arch=(x86_64)
url='https://kde.org/plasma-desktop/'
license=(LGPL-2.0-or-later)
depends=(glibc
         kcmutils
         kconfig
         kcoreaddons
         kcrash
         kdeclarative
         kglobalaccel
         kiconthemes
         ki18n
         kio
         kio-fuse
         kirigami
         kirigami-addons
         kitemviews
         knotifications
         kpipewire
         kservice
         kstatusnotifieritem
         kwayland
         kwindowsystem
         libstdc++
         libxkbcommon
         plasma-workspace # QML
         qt6-base
         qt6-declarative
         wayland
         xdg-desktop-portal)
makedepends=(extra-cmake-modules
             plasma-wayland-protocols
             wayland-protocols)
provides=(xdg-desktop-portal-impl)
groups=(plasma)
source=(https://download.kde.org/stable/plasma/$_dirver/$pkgname-$pkgver.tar.xz{,.sig}
        # Holo: To be documented
        0001-Skip-authentication-checks-for-Steam-in-the-screenca.patch
        # Holo: backport drop with Plasma > 6.8.5
        0002-globalshortcuts-Allow-modifier-only-shortcuts.patch)
sha256sums=('f67e2b7fee07a941b0de6294335d879a9bc0b5dc7dd3b48654dde373c67a9eb6'
            'SKIP'
            '2b790883268a5c9b6b544b2d72987f46cde18770c53325f5980eaf786d88b7e6'
            'a89ce6ada26fcffaf37a0bbd077317035853004381e476b75991fe8de579d9f8')
validpgpkeys=('E0A3EB202F8E57528E13E72FD7574483BB57B18D'  # Jonathan Esk-Riddell <jr@jriddell.org>
              '0AAC775BB6437A8D9AF7A3ACFE0784117FBCE11D'  # Bhushan Shah <bshah@kde.org>
              'D07BD8662C56CB291B316EB2F5675605C74E02CF'  # David Edmundson <davidedmundson@kde.org>
              '1FA881591C26B276D7A5518EEAAF29B42A678C20') # Marco Martin <notmart@gmail.com>

prepare() {
  patch -d $pkgname-$pkgver -Np1 -i "$srcdir/0001-Skip-authentication-checks-for-Steam-in-the-screenca.patch"
  patch -d $pkgname-$pkgver -Np1 -i "$srcdir/0002-globalshortcuts-Allow-modifier-only-shortcuts.patch"
}

build() {
  cmake -B build  -S $pkgname-$pkgver \
    -DKDE_INSTALL_LIBEXECDIR=lib \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
