pkgname=python-babel
pkgver=2.17.0
_core=46
pkgrel=1
pkgdesc="A collection of tools for internationalizing Python applications"
arch=('x86_64')
url="http://babel.pocoo.org/"
license=("BSD-3-Clause")
depends=(
    'python'
    'python-pytz'
)
makedepends=('python-setuptools')
source=(https://github.com/python-babel/babel/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz
    https://unicode.org/Public/cldr/${_core}/core.zip
    https://unicode.org/Public/cldr/${_core}/cldr-common-${_core}.0.zip)
noextract=(core.zip cldr-common-${_core}.0.zip)
sha256sums=(a52696499d9da7860726444c170f3481dc7409398392f3500783d01c07221bbf
    fbce9c2275862ad26668fb34783fe6c339f3d92ddfeb5a10a1775fb58181a15d
    fbce9c2275862ad26668fb34783fe6c339f3d92ddfeb5a10a1775fb58181a15d)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    cp ${srcdir}/core.zip cldr/cldr-core-${_core}.zip
    cp ${srcdir}/cldr-common-${_core}.0.zip cldr/cldr-common-${_core}.0.zip
}

build(){
    cd ${pkgname#*-}-${pkgver}

    python3 setup.py import_cldr
    python3 setup.py build
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 setup.py install --root=${pkgdir} --optimize=1 --skip-build
}
