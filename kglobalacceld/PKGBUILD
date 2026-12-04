# Maintainer: Antonio Rojas <arojas@archlinux.org>

pkgname=kglobalacceld
pkgver=6.8.2
_dirver=$(echo $pkgver | cut -d. -f1-3)
pkgrel=2
pkgdesc='Daemon providing Global Keyboard Shortcut (Accelerator) functionality'
arch=(x86_64)
url='https://kde.org/plasma-desktop/'
license=(LGPL-2.0-or-later)
depends=(glibc
         kconfig
         kcoreaddons
         kglobalaccel
         kio
         kjobwidgets
         kservice
         libstdc++
         qt6-base)
makedepends=(extra-cmake-modules)
groups=(plasma)
source=(https://download.kde.org/stable/plasma/$_dirver/$pkgname-$pkgver.tar.xz{,.sig}
        0001-Suppress-shortcut-release-event-if-key-isn-t-in-its-.patch # Holo: backport for better shortcut handling, drop in Plasma > 6.8.4
        0002-Track-every-held-global-shortcut-not-just-the-last-o.patch) # Holo: backport for better shortcut handling, drop in Plasma > 6.8.4
sha256sums=('aeedd8546b25e3907497eebb041f1ad3ca5044d9893b5cc654100a0312ecc3f6'
            'SKIP'
            '59ba5e58ff29c9fce5002266fd9b881a0aa7deca03d0a4c6c31555804782638b'
            '3333c4af553afa69cb7bf5b15d65092e1e45550b637f34f6797fe81edd0be058')
validpgpkeys=('E0A3EB202F8E57528E13E72FD7574483BB57B18D'  # Jonathan Esk-Riddell <jr@jriddell.org>
              '0AAC775BB6437A8D9AF7A3ACFE0784117FBCE11D'  # Bhushan Shah <bshah@kde.org>
              'D07BD8662C56CB291B316EB2F5675605C74E02CF'  # David Edmundson <davidedmundson@kde.org>
              '1FA881591C26B276D7A5518EEAAF29B42A678C20') # Marco Martin <notmart@gmail.com>

prepare() {
  patch -Np1 -d $pkgname-$pkgver -i ../0001-Suppress-shortcut-release-event-if-key-isn-t-in-its-.patch
  patch -Np1 -d $pkgname-$pkgver -i ../0002-Track-every-held-global-shortcut-not-just-the-last-o.patch
}

build() {
  cmake -B build  -S $pkgname-$pkgver \
    -DBUILD_TESTING=OFF \
    -DKDE_INSTALL_LIBEXECDIR=lib
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
