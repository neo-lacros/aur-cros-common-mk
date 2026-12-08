# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-common-mk
pkgver=0.0.1
pkgrel=3
pkgdesc='ChromiumOS common-mk GN/Ninja build framework and Arch Linux standalone packaging helpers'
arch=('any')
url='https://github.com/neo-lacros/cros-common-mk'
license=('BSD-3-Clause')
depends=(
  'abseil-cpp'
  'bash'
  'clang'
  'gn'
  'lld'
  'llvm'
  'ninja'
  'pkgconf'
  'python'
)
makedepends=('git')
checkdepends=('pkgconf')
options=('!strip')

_local_platform2_dir=""
_local_chromite_dir=""

_resolve_local_src() {
  _local_platform2_dir=""
  _local_chromite_dir=""

  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    local _base=""
    if _base="$(cd "${startdir:-$PWD}" && cd "${CROS_LOCAL_SRC}" 2>/dev/null && pwd)"; then
      if [[ -d "${_base}/tree/src/platform2/common-mk" && -d "${_base}/tree/chromite/lib" ]]; then
        _local_platform2_dir="${_base}/tree/src/platform2"
        _local_chromite_dir="${_base}/tree/chromite"
      elif [[ -d "${_base}/src/platform2/common-mk" && -d "${_base}/chromite/lib" ]]; then
        _local_platform2_dir="${_base}/src/platform2"
        _local_chromite_dir="${_base}/chromite"
      elif [[ -d "${_base}/platform2/common-mk" && -d "${_base}/chromite/lib" ]]; then
        _local_platform2_dir="${_base}/platform2"
        _local_chromite_dir="${_base}/chromite"
      fi
    fi
  fi
}

_resolve_local_src
source=(
  '0001-arch-standalone-common-mk.patch'
  '0002-mojom-bindings-public-deps.patch'
  '0003-drop-legacy-plugins-grpc.patch'
  "cros-common-mk::git+https://github.com/neo-lacros/cros-common-mk.git#tag=v${pkgver}"
)
sha256sums=(
  'f5021b952e702897812ff633d6f6f9efb9f2fed4442377197892cfacf93ae093'
  '85b4cc17901c7683c14a9177932e943456d158cb53956df84ad0e1bcaa765bad'
  'SKIP'
  'SKIP'
)
if [[ -z "${_local_platform2_dir}" ]]; then
  source+=(
    'platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
    'chromite::git+https://chromium.googlesource.com/chromiumos/chromite.git#branch=main'
  )
  sha256sums+=('SKIP' 'SKIP')
fi

prepare() {
  local src_platform2="${srcdir}/platform2"
  local src_chromite="${srcdir}/chromite"
  local src_helpers="${srcdir}/cros-common-mk"

  _resolve_local_src
  if [[ -n "${_local_platform2_dir}" ]]; then
    src_platform2="${_local_platform2_dir}"
    src_chromite="${_local_chromite_dir}"
  fi

  if [[ ! -d "${src_helpers}" ]]; then
    echo "ERROR: unable to locate the cros-common-mk helpers source tree" >&2
    return 1
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work/common-mk" "${srcdir}/work/chromite" "${srcdir}/work/helpers"

  install -Dm644 "${src_platform2}/.gn" "${srcdir}/work/.gn"
  install -Dm644 "${src_platform2}/LICENSE" "${srcdir}/work/LICENSE"
  install -Dm644 "${src_chromite}/LICENSE" "${srcdir}/work/LICENSE.chromite"

  tar -C "${src_platform2}/common-mk" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work/common-mk" -xf -

  tar -C "${src_chromite}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    --exclude='*_unittest.py' \
    --exclude='*_test.py' \
    --exclude='testdata' \
    -cf - __init__.py LICENSE lib utils | tar -C "${srcdir}/work/chromite" -xf -

  tar -C "${src_helpers}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/work/helpers" -xf -

  cd "${srcdir}/work"
  patch -Np1 -i "${srcdir}/0001-arch-standalone-common-mk.patch"
  patch -Np1 -i "${srcdir}/0002-mojom-bindings-public-deps.patch"
  patch -Np1 -i "${srcdir}/0003-drop-legacy-plugins-grpc.patch"
  ln -sfn common-mk/platform2.py "${srcdir}/work/platform2.py"
}

build() {
  chmod -R u+rwX,go+rX,go-w "${srcdir}/work"
  chmod 755 \
    "${srcdir}/work/helpers/platform2-arch-build" \
    "${srcdir}/work/helpers/cros-install-to-pkgdir" \
    "${srcdir}/work/helpers/gen-absl-pc.sh"
}

check() {
  export PYTHONDONTWRITEBYTECODE=1
  "${srcdir}/work/helpers/tests/test_install_primitives.sh"

  rm -rf "${srcdir}/check_pc" "${srcdir}/check_smoke"
  "${srcdir}/work/helpers/gen-absl-pc.sh" "${srcdir}/check_pc"
  PKG_CONFIG_PATH="${srcdir}/check_pc:/usr/lib/pkgconfig" \
    pkg-config --cflags --libs absl >/dev/null

  PYTHONPATH="${srcdir}/work" CROS_TELEMETRY_DISABLED=1 \
    python3 "${srcdir}/work/platform2.py" --help >/dev/null

  mkdir -p "${srcdir}/check_smoke/src" "${srcdir}/check_smoke/out" "${srcdir}/check_smoke/pkg"
  cat > "${srcdir}/check_smoke/src/smoke.cc" <<'EOF'
#include <iostream>
int main() {
  std::cout << "ok\n";
  return 0;
}
EOF
  cat > "${srcdir}/check_smoke/src/BUILD.gn" <<'EOF'
import("//common-mk/pkg_config.gni")

group("all") {
  deps = [
    ":smoke_bin",
    ":smoke_pc",
  ]
}

executable("smoke_bin") {
  sources = [ "smoke.cc" ]
  install_path = "bin"
}

generate_pkg_config("smoke_pc") {
  name = "smoke"
  description = "smoke test"
  version = "0.0.1"
  install = true
}
EOF

  CROS_COMMON_MK_DIR="${srcdir}/work" \
    "${srcdir}/work/helpers/platform2-arch-build" \
    --pkg smoke \
    --src "${srcdir}/check_smoke/src" \
    --out "${srcdir}/check_smoke/out" \
    --action deviterate

  CROS_COMMON_MK_DIR="${srcdir}/work" \
    "${srcdir}/work/helpers/platform2-arch-build" \
    --pkg smoke \
    --src "${srcdir}/check_smoke/src" \
    --out "${srcdir}/check_smoke/out" \
    --action install \
    | "${srcdir}/work/helpers/cros-install-to-pkgdir" \
      --pkgdir "${srcdir}/check_smoke/pkg" \
      --usr-merge

  test -x "${srcdir}/check_smoke/pkg/usr/bin/smoke_bin"
  test "$("${srcdir}/check_smoke/pkg/usr/bin/smoke_bin")" = "ok"
  test -f "${srcdir}/check_smoke/pkg/usr/lib/pkgconfig/smoke.pc"
}

package() {
  # Deterministic, explicit installation only: no conditional or fallback install logic.
  install -dm755 "${pkgdir}/usr/share/cros-common-mk"
  install -Dm644 "${srcdir}/work/.gn" "${pkgdir}/usr/share/cros-common-mk/.gn"
  cp -a --no-preserve=ownership "${srcdir}/work/common-mk" \
    "${pkgdir}/usr/share/cros-common-mk/common-mk"
  cp -a --no-preserve=ownership "${srcdir}/work/chromite" \
    "${pkgdir}/usr/share/cros-common-mk/chromite"
  ln -s common-mk/platform2.py "${pkgdir}/usr/share/cros-common-mk/platform2.py"

  install -Dm755 "${srcdir}/work/helpers/platform2-arch-build" \
    "${pkgdir}/usr/bin/platform2-arch-build"
  install -Dm755 "${srcdir}/work/helpers/cros-install-to-pkgdir" \
    "${pkgdir}/usr/bin/cros-install-to-pkgdir"
  install -Dm755 "${srcdir}/work/helpers/gen-absl-pc.sh" \
    "${pkgdir}/usr/lib/cros-common-mk/gen-absl-pc.sh"
  install -Dm644 "${srcdir}/work/helpers/cros-absl-pc.hook" \
    "${pkgdir}/usr/share/libalpm/hooks/cros-absl-pc.hook"

  install -Dm644 "${srcdir}/work/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "${srcdir}/work/LICENSE.chromite" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE.chromite"
}
