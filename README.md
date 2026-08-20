# Fixing Screen Brightness on ASUS TUF Gaming A15 FA506NCG — Ubuntu/Linux

## Overview

This document records the troubleshooting process and final fix for **screen brightness control not working on the built-in display** of an **ASUS TUF Gaming A15 FA506NCG** running Ubuntu/Linux.

The laptop has an **AMD integrated GPU + NVIDIA GeForce RTX 3050 Mobile** hybrid graphics configuration.

The initial symptom was:

* Screen brightness could be changed normally in Windows.
* Ubuntu's brightness slider and keyboard brightness keys did not physically change the built-in display brightness.
* `brightnessctl` appeared to change the brightness value successfully, but the physical screen remained unchanged.

The final solution was to make the AMD native backlight interface available by adding:

```text
acpi_backlight=native nvidia-wmi-ec-backlight.force=1
```

to the Linux kernel command line.

After this, Linux exposed `amdgpu_bl2`, which correctly controlled the physical display, and GNOME's normal brightness slider and keyboard controls worked.

---

## Hardware / Software Configuration

### Laptop

```text
Manufacturer: ASUSTeK COMPUTER INC.
Model: ASUS TUF Gaming A15 FA506NCG_FA506NCG
BIOS: FA506NCG.303
```

### GPUs

```text
01:00.0 VGA compatible controller:
NVIDIA Corporation GA107M [GeForce RTX 3050 Mobile]

05:00.0 VGA compatible controller:
Advanced Micro Devices, Inc. [AMD/ATI] HawkPoint2
```

### Kernel

```text
7.0.0-30-generic
```

### Desktop environment

```text
Ubuntu GNOME
```

---

# 1. Initial Symptom

Ubuntu detected a backlight device:

```text
nvidia_wmi_ec_backlight
```

but changing it did not physically change the screen.

The first check was:

```bash
ls -l /sys/class/backlight/
```

which returned:

```text
nvidia_wmi_ec_backlight
```

`brightnessctl` also detected this device:

```bash
brightnessctl
```

Output:

```text
Device 'nvidia_wmi_ec_backlight' of class 'backlight':
    Current brightness: 200 (100%)
    Max brightness: 200
```

---

# 2. Testing the NVIDIA WMI Backlight

Brightness values could be changed:

```bash
sudo brightnessctl set 50%
sudo brightnessctl set 100%
```

and Linux reported:

```text
Current brightness: 100 (50%)
```

and:

```text
Current brightness: 200 (100%)
```

However, **the physical screen did not change brightness**.

This initially suggested that the software interface existed but was not actually controlling the panel.

---

# 3. Identifying the GPU and Display Path

The laptop has both AMD and NVIDIA GPUs:

```bash
lspci | grep -E 'VGA|3D|Display'
```

Output:

```text
01:00.0 VGA compatible controller: NVIDIA Corporation GA107M [GeForce RTX 3050 Mobile] (rev a1)
05:00.0 VGA compatible controller: Advanced Micro Devices, Inc. [AMD/ATI] HawkPoint2 (rev ca)
```

The AMD GPU was successfully initialized by the kernel.

The important part of the kernel log was obtained using:

```bash
sudo dmesg | grep -Ei 'backlight|amdgpu|drm'
```

Among the output was:

```text
amdgpu 0000:05:00.0: [drm] eDP-1: PSR support 1, ...
```

This confirmed that the AMD GPU was managing the internal `eDP-1` display.

However, another line was especially important:

```text
amdgpu 0000:05:00.0: [drm] Skipping amdgpu DM backlight registration
```

This explained why there was no `amdgpu` backlight device.

---

# 4. Confirming the Backlight Interface Problem

The only backlight device was:

```bash
ls -l /sys/class/backlight/
```

```text
nvidia_wmi_ec_backlight
```

The NVIDIA WMI interface accepted brightness values, but its reported hardware value did not correspond correctly.

After setting the brightness to 10%:

```bash
sudo brightnessctl set 10%
```

Linux reported:

```text
Current brightness: 20 (10%)
```

But:

```bash
sudo cat /sys/class/backlight/nvidia_wmi_ec_backlight/actual_brightness
```

returned:

```text
0
```

while:

```bash
sudo cat /sys/class/backlight/nvidia_wmi_ec_backlight/brightness
```

returned:

```text
20
```

This showed a mismatch between the requested brightness and the driver's reported actual brightness.

---

# 5. Checking the Laptop's Firmware

The exact system model was identified with:

```bash
sudo dmidecode -s system-manufacturer
sudo dmidecode -s system-product-name
```

Output:

```text
ASUSTeK COMPUTER INC.
ASUS TUF Gaming A15 FA506NCG_FA506NCG
```

The BIOS was:

```text
FA506NCG.303
```

The kernel log also showed ASUS WMI initialization:

```text
asus_wmi: ASUS WMI generic driver loaded
```

and:

```text
asus-nb-wmi asus-nb-wmi: Detected ATK, not ASUSWMI, use DSTS
```

---

# 6. Testing `acpi_backlight=nvidia_wmi_ec`

A temporary GRUB test was performed using:

```text
acpi_backlight=nvidia_wmi_ec
```

This did **not** change the physical screen brightness.

Therefore, simply selecting the NVIDIA WMI EC interface was not sufficient.

---

# 7. Discovering the NVIDIA WMI EC Driver Parameter

The available module parameter was checked with:

```bash
modinfo nvidia_wmi_ec_backlight | grep -i parm
```

Output:

```text
parm: force:Force loading (disable acpi_backlight=xxx checks (bool)
```

This showed that the NVIDIA WMI EC backlight driver provides a `force` parameter.

---

# 8. Testing the Correct Combination

The decisive test was performed by temporarily adding these kernel parameters through the GRUB editor:

```text
acpi_backlight=native nvidia-wmi-ec-backlight.force=1
```

After booting with those parameters, the backlight devices were checked:

```bash
ls -l /sys/class/backlight/
```

The output changed to:

```text
amdgpu_bl2
nvidia_wmi_ec_backlight
```

This was the critical breakthrough.

The AMD GPU had now registered a native backlight interface:

```text
amdgpu_bl2
```

for the internal display.

---

# 9. Testing `amdgpu_bl2`

The AMD backlight interface was tested directly:

```bash
sudo brightnessctl -d amdgpu_bl2 set 50%
```

followed by:

```bash
sudo brightnessctl -d amdgpu_bl2 set 100%
```

Unlike the NVIDIA WMI interface, **the physical screen brightness changed correctly**.

This confirmed that:

* The physical panel supports brightness control.
* The AMD GPU is the correct display/backlight controller.
* `amdgpu_bl2` is the correct Linux backlight interface for this system.

The device reported:

```text
Device 'amdgpu_bl2' of class 'backlight':
    Current brightness: 61680 (100%)
    Max brightness: 61680
```

---

# 10. Making the Fix Permanent

The temporary GRUB parameters were added permanently to:

```text
/etc/default/grub
```

The relevant configuration became:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_backlight=native nvidia-wmi-ec-backlight.force=1"
```

Any existing kernel parameters should be preserved; only the two new parameters need to be added.

The GRUB configuration was then regenerated:

```bash
sudo update-grub
```

The command completed successfully and detected the installed kernel and Windows Boot Manager.

---

# 11. Verifying After Reboot

After rebooting, the backlight devices were checked again:

```bash
ls -l /sys/class/backlight/
```

The result was:

```text
amdgpu_bl2
nvidia_wmi_ec_backlight
```

Therefore the AMD native backlight interface survived the reboot and the fix was permanent.

---

# 12. Removing the Conflicting NVIDIA WMI Interface

The NVIDIA WMI backlight module was then temporarily unloaded:

```bash
sudo modprobe -r nvidia_wmi_ec_backlight
```

After unloading it:

```bash
ls -l /sys/class/backlight/
```

showed only:

```text
amdgpu_bl2
```

`brightnessctl` then selected the correct interface automatically:

```bash
brightnessctl
```

Output:

```text
Device 'amdgpu_bl2' of class 'backlight':
    Current brightness: 61680 (100%)
    Max brightness: 61680
```

Direct brightness testing confirmed that:

```bash
sudo brightnessctl set 30%
```

and:

```bash
sudo brightnessctl set 100%
```

physically changed the display.

---

# 13. Verifying the Hardware Keys

The laptop's brightness keys were tested independently using `libinput`:

```bash
sudo libinput debug-events
```

The following events were generated:

```text
KEY_BRIGHTNESSUP (225) pressed
KEY_BRIGHTNESSUP (225) released
KEY_BRIGHTNESSDOWN (224) pressed
KEY_BRIGHTNESSDOWN (224) released
```

This confirmed that the laptop's hardware brightness keys were functioning correctly at the input layer.

---

# 14. GNOME Brightness Control

GNOME was confirmed to be running with:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

which returned:

```text
ubuntu:GNOME
```

GNOME's brightness-related D-Bus interface was also present:

```text
org.gnome.Shell.Brightness
```

with:

```text
HasBrightnessControl = true
```

After the AMD backlight interface was made available and GNOME's brightness handling was refreshed, the normal Ubuntu brightness controls began working.

The following all worked correctly:

* GNOME brightness slider
* Brightness-up key
* Brightness-down key
* `brightnessctl`

---

# 15. Final Result

The original configuration effectively looked like:

```text
Internal panel (eDP-1)
        ↓
AMD GPU / amdgpu
        ↓
amdgpu skips native backlight registration
        ↓
nvidia_wmi_ec_backlight becomes the available interface
        ↓
brightness value changes
        ↓
physical screen does NOT change
```

The working configuration is:

```text
Internal panel (eDP-1)
        ↓
AMD GPU / amdgpu
        ↓
amdgpu_bl2
        ↓
physical screen brightness changes correctly
        ↓
GNOME slider + keyboard keys work
```

The permanent kernel parameters are:

```text
acpi_backlight=native nvidia-wmi-ec-backlight.force=1
```

---

# 16. Final Fix — Quick Reference

For this specific ASUS TUF Gaming A15 configuration, the fix is:

### Edit GRUB

```bash
sudo nano /etc/default/grub
```

Add:

```text
acpi_backlight=native nvidia-wmi-ec-backlight.force=1
```

to the existing:

```text
GRUB_CMDLINE_LINUX_DEFAULT
```

For example:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_backlight=native nvidia-wmi-ec-backlight.force=1"
```

### Regenerate GRUB

```bash
sudo update-grub
```

### Reboot

```bash
sudo systemctl reboot -i
```

### Verify

```bash
ls -l /sys/class/backlight/
```

You should see:

```text
amdgpu_bl2
```

Then test:

```bash
brightnessctl
```

and, if necessary:

```bash
sudo brightnessctl -d amdgpu_bl2 set 50%
sudo brightnessctl -d amdgpu_bl2 set 100%
```

---

# 17. Diagnostic Commands

For anyone experiencing the same issue, these are the most useful diagnostic commands from this investigation:

### Identify GPUs

```bash
lspci | grep -E 'VGA|3D|Display'
```

### Check available backlight devices

```bash
ls -l /sys/class/backlight/
```

### Check kernel backlight/AMD/NVIDIA messages

```bash
sudo dmesg | grep -Ei 'backlight|amdgpu|drm'
```

### Check current kernel parameters

```bash
cat /proc/cmdline
```

### Check brightness device

```bash
brightnessctl
```

### Check actual vs requested brightness

```bash
cat /sys/class/backlight/<device>/actual_brightness
cat /sys/class/backlight/<device>/brightness
```

### Identify laptop model

```bash
sudo dmidecode -s system-manufacturer
sudo dmidecode -s system-product-name
```

### Inspect NVIDIA WMI backlight module parameters

```bash
modinfo nvidia_wmi_ec_backlight | grep -i parm
```

### Check hardware brightness events

```bash
sudo libinput debug-events
```

---

# 18. Important Notes

This fix was verified on:

```text
Laptop: ASUS TUF Gaming A15 FA506NCG_FA506NCG
BIOS: FA506NCG.303
GPU: AMD integrated graphics + NVIDIA GeForce RTX 3050 Mobile
Kernel: 7.0.0-30-generic
Desktop: Ubuntu GNOME
```

The exact backlight device name (`amdgpu_bl2`) may differ on another system. For example, another laptop might expose `amdgpu_bl0`, `amdgpu_bl1`, or another name.

Therefore, **do not blindly copy the device name**. Check:

```bash
ls -l /sys/class/backlight/
```

and use the AMD device exposed by your own system.

Likewise, the kernel parameters may not be appropriate for every ASUS, AMD, or NVIDIA laptop. The important diagnostic indicator in this case was:

```text
[drm] Skipping amdgpu DM backlight registration
```

combined with an ineffective:

```text
nvidia_wmi_ec_backlight
```

interface.

---

# 19. Troubleshooting Timeline

For reference, the investigation followed this sequence:

```text
Brightness doesn't work
        ↓
Check /sys/class/backlight
        ↓
Only nvidia_wmi_ec_backlight exists
        ↓
brightnessctl changes value but screen doesn't change
        ↓
Check dmesg
        ↓
"Skipping amdgpu DM backlight registration"
        ↓
Identify exact ASUS model
        ↓
Test acpi_backlight=nvidia_wmi_ec
        ↓
No improvement
        ↓
Inspect nvidia_wmi_ec_backlight module
        ↓
Discover force parameter
        ↓
Test:
acpi_backlight=native
nvidia-wmi-ec-backlight.force=1
        ↓
amdgpu_bl2 appears
        ↓
Direct brightness control works
        ↓
Make parameters permanent
        ↓
Reboot
        ↓
amdgpu_bl2 persists
        ↓
GNOME brightness controls work
        ↓
PROBLEM SOLVED
```

# Conclusion

The problem was not a damaged display, faulty brightness keys, or a missing proprietary NVIDIA driver.

The key issue was the **Linux backlight interface selected for the internal display**. On this ASUS TUF A15 configuration, `amdgpu` was skipping native backlight registration, leaving `nvidia_wmi_ec_backlight` as the exposed interface. That interface accepted brightness values but did not physically control the panel.

Using:

```text
acpi_backlight=native nvidia-wmi-ec-backlight.force=1
```

allowed the AMD driver to expose `amdgpu_bl2`, which correctly controlled the internal display.

The final result was full brightness control through:

* GNOME's brightness slider
* Hardware brightness keys
* `brightnessctl`
