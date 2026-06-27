# Maintainer: Martin Diehl <aur@martin-diehl.net>
# Contributor: Gianluca Pettinello <g_pet@hotmail.com>
# Contributor: Alad Wenter <alad@archlinux.org>
# Contributor: Jingbei Li <i@jingbei.li>
# Contributor: Simon Pintarelli <simon.pintarelli@gmail.com>
# Contributor: Feng Wang <wanng.fenng@gmail.com>
pkgname=trilinos-full
#pkgname=(trilinos-full pytrilinos)
pkgver=17.1.1
_pkgver=${pkgver//./-}
pkgrel=1
pkgdesc="algorithms for the solution of large-scale scientific problems with Charon TCAD and Xyce circuit simulator support"
arch=('x86_64')
url="http://trilinos.org"
license=('LGPL3')
depends=('python' 'lapack' 'boost' 'netcdf-openmpi' 'libmatio' 'libx11' 'hdf5-openmpi' 'suitesparse' 'gcc-fortran' 'openmpi' 'scalapack')
makedepends=('gcc-fortran' 'perl' 'blas' 'cmake' 'bc' 'python-numpy')
provides=('trilinos' 'trilinos-sacado' 'trilinos-ml' 'trilinos-muelu' 'zoltan' 'kokkos' 'trilinos-panzer' 'trilinos-stk' 'trilinos-thyra' 'trilinos-piro' 'trilinos-tempus' 'trilinos-amesos2' 'trilinos-ifpack2' 'trilinos-stratimikos' 'trilinos-teko' 'trilinos-shylu' 'trilinos-seacas' 'trilinos-nox' 'trilinos-trilinoscouplings')

build() {
  cmake -S Trilinos-trilinos-release-"$_pkgver" \
        -B build \
        -D CMAKE_INSTALL_PREFIX:PATH=/usr \
        -D BUILD_SHARED_LIBS:BOOL=ON \
        -D Trilinos_ENABLE_SECONDARY_TESTED_CODE:BOOL=ON \
        -D Trilinos_ENABLE_TESTS:BOOL=OFF \
        -D Trilinos_ENABLE_TrilinosFrameworkTests:BOOL=OFF \
        -D Trilinos_ENABLE_TrilinosATDMConfigTests:BOOL=OFF \
        -D Trilinos_ENABLE_PyTrilinos2:BOOL=OFF \
        \
        "# --- Core packages (always needed) ---" \
        -D Trilinos_ENABLE_Teuchos=ON \
        -D Trilinos_ENABLE_Kokkos=ON \
        -D Trilinos_ENABLE_KokkosKernels=ON \
        -D Trilinos_ENABLE_Sacado=ON \
        \
        "# --- Tpetra linear algebra stack ---" \
        -D Trilinos_ENABLE_Tpetra=ON \
        -D Trilinos_ENABLE_Xpetra=ON \
        -D Trilinos_ENABLE_Ifpack2=ON \
        -D Trilinos_ENABLE_Amesos2=ON \
        -D Trilinos_ENABLE_Belos=ON \
        -D Trilinos_ENABLE_Anasazi=ON \
        \
        "# --- Thyra solver abstractions ---" \
        -D Trilinos_ENABLE_Thyra=ON \
        -D NOX_ENABLE_ThyraTpetraAdapters=ON \
        -D Trilinos_ENABLE_Stratimikos=ON \
        \
        "# --- NOX nonlinear solvers + LOCA bifurcation ---" \
        -D Trilinos_ENABLE_NOX=ON \
        -D Trilinos_ENABLE_Piro=ON \
        -D Trilinos_ENABLE_Tempus=ON \
        -D NOX_ENABLE_ABSTRACT_IMPLEMENTATION_THYRA=ON \
        \
        "# --- Multilevel preconditioning ---" \
        -D Trilinos_ENABLE_MueLu=ON \
        -D Trilinos_ENABLE_Teko=ON \
        \
        "# --- TCAD (Charon) finite element stack ---" \
        -D Trilinos_ENABLE_Panzer=ON \
        -D Trilinos_ENABLE_STK=ON \
        -D Trilinos_ENABLE_Phalanx=ON \
        -D Trilinos_ENABLE_Intrepid2=ON \
        -D Trilinos_ENABLE_SEACAS=ON \
        -D Trilinos_ENABLE_Zoltan=ON \
        -D Trilinos_ENABLE_Zoltan2=ON \
        \
        "# --- Xyce circuit solver support ---" \
        -D Trilinos_ENABLE_ShyLU=ON \
        -D Trilinos_ENABLE_Stokhos=ON \
        -D Trilinos_ENABLE_ROL=ON \
        \
        "# --- Coupling and utilities ---" \
        -D Trilinos_ENABLE_TrilinosCouplings=ON \
        \
        "# --- TPL / Third-Party Library enables ---" \
        -D TPL_ENABLE_gtest:BOOL=OFF \
        -D TPL_ENABLE_MPI:BOOL=ON \
        -D TPL_ENABLE_HDF5:BOOL=ON \
        -D HDF5_LIBRARY_NAMES:STRING='hdf5;hdf5_hl;hdf5_tools' \
        -D Trilinos_ENABLE_COMPLEX_DOUBLE:BOOL=ON \
        \
        "# --- SuiteSparse (AMD, UMFPACK) ---" \
        -D Trilinos_ENABLE_AMD:BOOL=ON \
        -D AMD_INCLUDE_DIRS:PATH=/usr/include/suitesparse \
        -D AMD_LIBRARY_DIRS:PATH=/usr/lib \
        -D TPL_ENABLE_UMFPACK:BOOL=ON \
        -D UMFPACK_INCLUDE_DIRS:PATH=/usr/include/suitesparse \
        -D TPL_UMFPACK_INCLUDE_DIRS:PATH=/usr/include/suitesparse \
        \
        "# --- Fortran interface ---" \
        -D Zoltan_ENABLE_F90INTERFACE:BOOL=ON \
        \
        "# --- Compiler flags ---" \
        -D CMAKE_C_FLAGS="$CFLAGS -Wno-incompatible-pointer-types" \
        -D CMAKE_Fortran_FLAGS="$FCFLAGS -fallow-argument-mismatch"
  make -C build
}

check() {
  cd build
  ctest
}

package() {
  pkgdesc="Trilinos C++ libraries for Charon TCAD and Xyce circuit simulator"
  depends=('python' 'lapack' 'boost' 'netcdf-openmpi' 'libmatio' 'libx11' 'hdf5-openmpi' 'suitesparse' 'gcc-fortran' 'openmpi' 'scalapack')
  provides=('trilinos')
  conflicts=('trilinos')

  DESTDIR="${pkgdir}" cmake --install build

# Remove PyTrilinos2 artifacts - those go in pytrilinos
  local _pyver
  _pyver="$(python -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')"
  rm -rf "${pkgdir}/usr/lib/python${_pyver}/site-packages/PyTrilinos2"

  install -d -m755 "${pkgdir}/usr/share/licenses/${pkgname}"
  install -m644 Trilinos-trilinos-release-"$_pkgver"/LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}

#package_pytrilinos() {
#  pkgdesc="PyTrilinos2 Python bindings for Trilinos"
#  depends=('trilinos-full' 'python' 'python-pybind11_rc' 'binder' 'libtorch')
#  arch=('x86_64')
#
#  local _sitepkg
#  _sitepkg="$(python -c 'import site; print(site.getsitepackages()[0])')"
#
#  install -d -m755 "${pkgdir}${_sitepkg}/PyTrilinos2"
#  cp -r "${srcdir}/build/packages/PyTrilinos2/python/"* "${pkgdir}${_sitepkg}/PyTrilinos2/"
#  install -Dm755 "${srcdir}/build/packages/PyTrilinos2/src/PyTrilinos2.so" "${pkgdir}${_sitepkg}/PyTrilinos2/PyTrilinos2.so"
#
#  install -d -m755 "${pkgdir}/usr/share/licenses/${pkgname}"
#  install -m644 Trilinos-trilinos-release-"$_pkgver"/LICENSE "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
#}
