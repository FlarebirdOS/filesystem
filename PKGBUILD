pkgname=filesystem
pkgver=$(date -u --iso | sed 's@-@@g')
pkgrel=1
pkgdesc="Base Flarebird Linux files"
arch=('x86_64')
url="https://flarebirdos.github.io"
license=('GPL-3.0-or-later')
groups=('base')
backup=(etc/fstab
    etc/group
    etc/hostname
    etc/hosts
    etc/issue
    etc/locale.conf
    etc/os-release
    etc/passwd
    etc/vconsole.conf)
source=(flarebird-logo-text-dark.svg
    flarebird-logo-text.svg
    flarebird-logo.png
    flarebird-logo.svg
    flarebird-release
    fstab
    group
    hostname
    hosts
    issue
    locale.conf
    os-release
    passwd
    vconsole.conf)
sha256sums=(46737ee259ff4cc0a49829390b9aa96ed9885d03a01faff6507066d4da52b238
    f68233011114af0397a68dbbbe757fa909a4abe075616c5e05c80b381d3e4a65
    21ec501afb807d908c0366c346a4f9e097ef9cf9d7fc09051fae0bd75a838205
    67e624320806d383f071bfda4b1649e42e2988c62a43dcfe0de49b2f1e5c2ebc
    e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
    45d48dd125685c737136fc3deae94887bbdba46a5fb59244fb1ffb39cadb6620
    005ef4e65e0f761e5d0f4b707c7f288e2492681cfe9835ff8caa8edfc33c1bc2
    d91aff41e4fbf47a1e21a9a63a4aa05f18d36c6625c68f51ca6d4972533b9726
    7a1e529150c9d03b12f64ba9b748feac2b5670e3649b64b5e7e972c62e6ab39d
    9eb10f5f5d473dce1e567219fceb6a5a5ca191cfa45bc6f890535e154f62de34
    0328593405c8c79ba4677a7d227cff0af65fcf4e6fde227bd80762900bf2cd80
    32cdce4d0fd69c89863ce9ab55e0dafc5e5f3f46b42bd287b36adddb00f2c4a2
    7817ee628fccd203d7f1bcc20f0afbbaaae615b5bc900314995da35764df0b47
    d3b9e5e1c2165a0d04fe7d81e1be296e3b33cd7d4ee2770fd85d775625d7ca67)

package() {

    install -vdm755 ${pkgdir}/{etc,var,usr/{bin,lib,lib64,sbin}}

    for i in bin lib lib64 sbin; do
        ln -sv usr/${i} ${pkgdir}/${i}
    done

    install -vdm755  ${pkgdir}/dev
    install -vdm555  ${pkgdir}/{proc,sys}
    install -vdm1777 ${pkgdir}/run

    install -vdm755  ${pkgdir}/{boot,home,media,mnt,opt,srv}

    install -vdm755  ${pkgdir}/etc/{opt,sysconfig}
    install -vdm755  ${pkgdir}/usr/share/{color,dict,doc,info,locale,man}
    install -vdm755  ${pkgdir}/usr/share/{misc,pixmaps,terminfo,zoneinfo}
    install -vdm755  ${pkgdir}/usr/share/man/man{1..8}
    install -vdm755  ${pkgdir}/var/{cache,local,log,mail,opt,spool}
    install -vdm755  ${pkgdir}/var/lib/{color,misc,locate}

    ln -sfv /run ${pkgdir}/var/run
    ln -sfv /run/lock ${pkgdir}/var/lock

    install -vdm0750 ${pkgdir}/root
    install -vdm1777 ${pkgdir}/{tmp,var/tmp}

    ln -sv /proc/self/mounts ${pkgdir}/etc/mtab

    install -vm644 ${srcdir}/fstab ${pkgdir}/etc/fstab
    install -vm644 ${srcdir}/flarebird-release ${pkgdir}/etc/flarebird-release
    install -vm644 ${srcdir}/group ${pkgdir}/etc/group
    install -vm644 ${srcdir}/hostname ${pkgdir}/etc/hostname
    install -vm644 ${srcdir}/hosts ${pkgdir}/etc/hosts
    install -vm644 ${srcdir}/issue ${pkgdir}/etc/issue
    install -vm644 ${srcdir}/locale.conf ${pkgdir}/etc/locale.conf
    install -vm644 ${srcdir}/os-release ${pkgdir}/etc/os-release
    install -vm644 ${srcdir}/passwd ${pkgdir}/etc/passwd
    install -vm644 ${srcdir}/vconsole.conf ${pkgdir}/etc/vconsole.conf

    touch ${pkgdir}/var/log/{btmp,lastlog,faillog,wtmp}
    chgrp -v 13   ${pkgdir}/var/log/lastlog
    chmod -v 664  ${pkgdir}/var/log/lastlog
    chmod -v 600  ${pkgdir}/var/log/btmp

    install -vm644 ${srcdir}/flarebird-{logo-text-dark.svg,logo-text.svg,logo.png,logo.svg} ${pkgdir}/usr/share/pixmaps/
}
