FROM fedora:rawhide

COPY test/dependency_packages.txt /tmp/dependency_packages.txt
RUN dnf update -y \
  && dnf install -y $(cat /tmp/dependency_packages.txt) \
  && rm -f /tmp/dependency_packages.txt \
  && dnf clean all

RUN mkdir /kdump-anaconda-addon
WORKDIR /kdump-anaconda-addon
