Epson PPD files for Armbian ARM64

IMPORTANT
These are experimental PPD definitions, not vendor-certified drivers.

1) Epson LQ-2190
   Generic Epson 24-pin raster PPD. Requires the CUPS rastertoepson filter.
   LQ-2190 speaks ESC/P2 and IBM PPDS emulation. A generic 24-pin raster
   driver may not expose all model-specific options.

2) Epson L3210
   Experimental PPD using epson-escpr-wrapper. The ESC/P-R filter is
   model-aware. The model number in this generic PPD is a placeholder.
   CUPS may accept the PPD while actual printing fails or is incorrect.
   Do not treat this as a confirmed working driver.

Before installation, on the Armbian box run:
  ls -l /usr/lib/cups/filter/rastertoepson
  ls -l /usr/lib/cups/filter/epson-escpr-wrapper
  dpkg -L printer-driver-gutenprint | grep -i lq
  lpinfo -m | grep -Ei 'LQ|L31|L32'

If rastertoepson is missing, do not add the LQ queue with this PPD.
If epson-escpr-wrapper is missing, do not add the L3210 queue.

Install only after confirming the filter:
  sudo install -d -m 755 /usr/local/share/ppd/epson
  sudo install -m 644 Epson-LQ-2190-Generic24pin.ppd /usr/local/share/ppd/epson/
  sudo install -m 644 Epson-L3210-Experimental-ESC-P-R.ppd /usr/local/share/ppd/epson/

The PPD is not the USB device URI. Find the actual URI with:
  /usr/sbin/lpinfo -v

Add queues only after checking filters and URI:
  sudo lpadmin -p Epson_LQ2190 -E -v 'DEVICE_URI_HERE' -P /usr/local/share/ppd/epson/Epson-LQ-2190-Generic24pin.ppd
  sudo lpadmin -p Epson_L3210 -E -v 'DEVICE_URI_HERE' -P /usr/local/share/ppd/epson/Epson-L3210-Experimental-ESC-P-R.ppd

Replace DEVICE_URI_HERE with the exact URI returned for each connected printer.
Do not reuse one USB URI for both printers.

3) Epson LX-310
   Generic Epson 9-pin raster PPD. Requires /usr/lib/cups/filter/rastertoepson.
   It is not an Epson-certified LX-310 driver; verify print output with a test page.
   LX-310 supports ESC/P and IBM PPDS emulation.

Additional PPD:
  Epson-LX-310-Generic9pin.ppd

Install:
  sudo install -m 644 Epson-LX-310-Generic9pin.ppd /usr/local/share/ppd/epson/

Add queue only after confirming the actual USB URI:
  sudo lpadmin -p Epson_LX310 -E -v 'EXACT_DEVICE_URI' -P /usr/local/share/ppd/epson/Epson-LX-310-Generic9pin.ppd

Use the exact URI returned by /usr/sbin/lpinfo -v. Do not guess or reuse another printer's URI.
