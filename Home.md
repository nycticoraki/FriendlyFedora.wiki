Welcome to the FriendlyFedora wiki!

VMware:
```
git clone https://github.com/rathann/vmware-horizon-client.git
cd vmware-horizon-client
wget https://docs.vmware.com/en/VMware-Horizon-Client-for-Linux/2006/rn/horizon-client-linux-2006-release-notes.html
wget https://docs.vmware.com/en/VMware-Horizon-Client-for-Linux/2006/horizon-client-linux-installation.pdf
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install x264-libs
fedpkg srpm OR fedpkg --release f33 srpm (change release to whichever fedora version you're using)
sudo dnf install execstack chrpath
rpmbuild --rebuild vmware-horizon-client-2006.8.0.0.16522670-4.fc33.src.rpm
cd ~/rpmbuild/RPMS/x86_64
sudo dnf install vmware-horizon-client* --skip-broken


```