FROM ghcr.io/inginious/env-base:latest

LABEL org.inginious.grading.name="gcc14"

RUN dnf install -y \
    gcc \
    gcc-c++ \
    make \
    binutils \
    gdb \
    valgrind \
    strace \
    ltrace \
    git \
    vim-enhanced \
    && dnf clean all
