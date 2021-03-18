### Downloads 
Application: 
https://my.vmware.com/en/web/vmware/downloads/details?downloadGroup=CART21FQ4_LIN64_2012&productId=1027&rPId=59099#product_downloads

Open Source License: 
https://my.vmware.com/en/web/vmware/downloads/details?downloadGroup=CART21FQ4_CARTANDLINUX_OSS&productId=1027

Existing Spec: 
https://github.com/rathann/vmware-horizon-client

Build:
```
git clone https://github.com/rathann/vmware-horizon-client.git
cd vmware-horizon-client
wget https://docs.vmware.com/en/VMware-Horizon-Client-for-Linux/2006/rn/horizon-client-linux-2006-release-notes.html
wget https://docs.vmware.com/en/VMware-Horizon-Client-for-Linux/2006/horizon-client-linux-installation.pdf
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install chrpath x264-libs desktop-file-utils execstack systemd-rpm-macros zstd # BuildRequires
./vmware-horizon-client-mktarball.sh
fedpkg --release f33 srpm # change release with new versions of Fedora
rpmbuild --rebuild vmware-horizon-client-2006.8.0.0.16522670-4.fc35.src.rpm
sudo dnf install $HOME/rpmbuild/RPMS/vmware-horizon-client-* --skip-broken # mmr has unmet dependencies, not a problem so far
```

Create Repo (optional)

Launch Application