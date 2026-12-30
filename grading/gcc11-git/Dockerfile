# Inherit from the base container, which have all the needed script to launch tasks
FROM ghcr.io/inginious/env-base:latest
LABEL org.inginious.grading.name="gcc11"

# Rocky Linux 10 no longer ships GCC Toolset 11: use the system GCC (14), with the tools
# the toolset used to provide.
RUN dnf install -y gcc gcc-c++ make binutils gdb valgrind strace ltrace git vim-enhanced && \
    dnf clean all
