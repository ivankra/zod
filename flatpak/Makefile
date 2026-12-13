# make | make run | make bundle | make clean
# make install-amd64 | install-arm64 | bundle-amd64 | bundle-arm64
# Another arch than this machine's builds under qemu (slow).
APP      := io.github.fenio.Zod
FLATHUB  := https://flathub.org/repo/flathub.flatpakrepo
SUDO     := $(if $(filter 0,$(shell id -u)),,sudo)
farch     = $(subst amd64,x86_64,$(subst arm64,aarch64,$1))
HOST     := $(subst x86_64,amd64,$(subst aarch64,arm64,$(shell uname -m)))
ARCHES   ?= $(HOST)
BUILDER  := flatpak-builder --user --force-clean --install-deps-from=flathub \
            $(if $(wildcard /dev/fuse),,--disable-rofiles-fuse)

.PHONY: install install-amd64 install-arm64 run bundle bundle-amd64 bundle-arm64 deps clean
.NOTPARALLEL:   # builds share the repo and cache

# foreign arch: register qemu unless already there
QEMU = $(if $(filter-out $(HOST),$*),[ -e /proc/sys/fs/binfmt_misc/qemu-$(call farch,$*) ] \
  || $(SUDO) apt-get install -y qemu-user-binfmt || $(SUDO) apt-get install -y qemu-user-static)

install: install-$(HOST)

install-amd64 install-arm64: install-%: deps
	$(QEMU)
	$(BUILDER) --arch=$(call farch,$*) --install build-dir-$* $(APP).yml

run:
	flatpak run $(APP)

bundle: $(ARCHES:%=bundle-%)

bundle-amd64 bundle-arm64: bundle-%: deps
	$(QEMU)
	$(BUILDER) --arch=$(call farch,$*) --repo=repo build-dir-$* $(APP).yml
	flatpak build-bundle --arch=$(call farch,$*) --runtime-repo=$(FLATHUB) repo zod-$*.flatpak $(APP)

deps:
	@command -v flatpak-builder >/dev/null || $(SUDO) apt-get install -y flatpak flatpak-builder
	flatpak remote-add --user --if-not-exists flathub $(FLATHUB)

clean:
	rm -rf build-dir* repo .flatpak-builder zod-*.flatpak
