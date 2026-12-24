# Samsung Xpress M2070W on Ubuntu 26.04 (USB)

## Install

1. Plug in the printer, turn it on, and check that it is detected:

   ```bash
   lsusb | grep -i samsung
   ```

2. Install CUPS:

   ```bash
   sudo apt update
   sudo apt install cups cups-client
   ```

3. Download `uld_V1.00.39_01.17.tar.gz` from
   [HP's Samsung driver page](https://support.hp.com/us-en/drivers/samsung-xpress-sl-m2026-laser-printer-series/16462610),
   then install it:

   ```bash
   cd ~/Downloads
   tar -xf uld_V1.00.39_01.17.tar.gz
   cd uld
   sudo ./install.sh
   sudo systemctl restart cups
   ```

4. Find the USB address and the driver name:

   ```bash
   sudo lpinfo -v | grep usb
   lpinfo -m | grep -i m2070
   ```

5. Add the printer and make it the default:

   ```bash
   sudo lpadmin -p M2070W -E -v "usb://Samsung/M2070%20Series?serial=ZF5RB8KH8D01VEW&interface=1" -m "uld-samsung/Samsung_M2070_Series.ppd"
   sudo lpadmin -d M2070W
   ```

   For another printer, replace the name, the `-v` address and the `-m` driver
   with the values from step 4.

## Print

```bash
lp file.pdf                          # default printer
lp -d M2070W file.pdf                # choose the printer
lp -n 2 file.pdf                     # 2 copies
lp -P 1-3 file.pdf                   # pages 1 to 3
lp -o media=A4 -o fit-to-page file.pdf
```

From an app: **Ctrl+P**, then choose **M2070W**.

## Manage

```bash
lpstat -t                  # printer status and queue
cancel -a M2070W           # cancel all jobs
sudo cupsenable M2070W     # resume a paused printer
sudo lpadmin -x M2070W     # remove the printer
```
