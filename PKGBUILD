# Maintainer: Jordan Milner <jordan.l.milner@gmail.com>
# Adapted for RØDECaster Duo
pkgname=rodecaster-duo-pipewire
pkgver=1.0.0
pkgrel=1
pkgdesc="PipeWire/WirePlumber configuration for RODE RODECaster Duo with proper channel names"
arch=('any')
url="https://github.com/jmilnz/rodecaster-pro2-pipewire"
license=('MIT')
depends=('pipewire' 'wireplumber')
source=(
    '50-rodecaster-duo.conf'
    '51-rodecaster-duo-rename.conf'
    'LICENSE'
)
sha256sums=(
    '767fd584c601aea73cb6278fedc4b6d0bd17f9064435365190d74141fbe80342'
    'a84c3a6474467f8e7c563f5b9225d7aedc207fad798b5ab0181668c1fe5c66dd'
    'cfa77bfffb8256eec180f2b9b478b8e40e5cebcf7e9ad18f834beb64c716d719'
)

package() {
    # PipeWire config for pro-audio profile
    install -Dm644 "$srcdir/50-rodecaster-duo.conf" \
        "$pkgdir/usr/share/pipewire/pipewire.conf.d/50-rodecaster-duo.conf"

    # WirePlumber config for device renaming
    install -Dm644 "$srcdir/51-rodecaster-duo-rename.conf" \
        "$pkgdir/usr/share/wireplumber/wireplumber.conf.d/51-rodecaster-duo-rename.conf"

    # License
    install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
