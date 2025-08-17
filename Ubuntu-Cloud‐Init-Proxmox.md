1. Download the ISO using the GUI (tested on https://cloud-images.ubuntu.com/plucky/current/plucky-server-cloudimg-amd64.img)
1. Create the VM via CLI
```bash
qm create 5000 --memory 2048 --core 2 --name ubuntu-plucky-cloud --net0 virtio,bridge=vmbr0
cd /mnt/pve/TNasBackup/template/iso/
qm importdisk 5000 plucky-server-cloudimg-amd64.img <YOUR VM STORAGE HERE>
qm set 5000 --scsihw virtio-scsi-pci --scsi0 <YOUR VM STORAGE HERE>:5000/vm-5000-disk-0
qm set 5000 --ide2 <YOUR VM STORAGE HERE>:cloudinit
qm set 5000 --boot c --bootdisk scsi0
qm set 5000 --serial0 socket --vga serial0
```
3. Expand the VM disk size to a suitable size (suggested 10 GB)
```bash
qm disk resize 5000 scsi0 10G
```
4. Create the Cloud-Init template 
5. Deploy new VMs by cloning the template (full clone)
