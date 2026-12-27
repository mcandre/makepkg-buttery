# Maintainer: Andrew Pennebaker <n4jm4@pm.me>
pkgname='buttery'
pkgver='0.0.0-git'
pkgrel='1'
pkgdesc='gif video editor'
arch=(
    'aarch64'
    'loong64'
    'riscv64'
    'x86_64'
)
url='https://github.com/mcandre/buttery'
license=('0BSD')
depends=()
makedepends=('go')
source=("${pkgname}::git+${url}.git")
sha256sums=('SKIP')

pkgver() {
    cd "$pkgname"
    git describe --long --abbrev=7 | sed 's/\([^-]*-g\)/r\1/;s/-/./g'
}

prepare() {
    cd "${pkgname}-${pkgver}"
    mkdir -p build
}

build() {
    cd "${pkgname}-${pkgver}"
    export CGO_CPPFLAGS="${CPPFLAGS}"
    export CGO_CFLAGS="${CFLAGS}"
    export CGO_CXXFLAGS="${CXXFLAGS}"
    export CGO_ENABLED='0'
    export CGO_LDFLAGS="${LDFLAGS}"
    export GOFLAGS="-trimpath -mod=vendor -modcacherw"
    go build -o "build/${pkgname}" ./cmd/...
}

package() {
    cd "${pkgname}-${pkgver}"
    install -Dm755 "build/${pkgname}" "${pkgdir}/usr/bin/${pkgname}"
    install -Dm644 "./man/man1/${pkgname}.1" "${pkgdir}/usr/share/man/man1/${pkgname}.1"
    install -Dm644 LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
