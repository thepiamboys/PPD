Epson PPD files for Armbian ARM64

1) Epson EcoTank L3210 (Recommended: Gutenprint CMYK)
   File: Epson-L3210-Gutenprint-CMYK.ppd
   Compiled from verified CUPS+Gutenprint v5.3.4 (escp2-l310) with A4 & RGB color defaults.
   Requires the CUPS Gutenprint filter:
     /usr/lib/cups/filter/rastertogutenprint.5.3 (package: printer-driver-gutenprint)

   Legacy/experimental fallback:
     Epson-L3210-Experimental-ESC-P-R.ppd (uses epson-escpr-wrapper; L3210 is not in the
     upstream printer-driver-escpr model table and may print monochrome on some setups).

2) Epson LQ-2190
   File: Epson-LQ-2190-Generic24pin.ppd
   Generic Epson 24-pin raster PPD. Requires /usr/lib/cups/filter/rastertoepson.
   LQ-2190 speaks ESC/P2 and IBM PPDS emulation.

3) Epson LX-310
   File: Epson-LX-310-Generic9pin.ppd
   Generic Epson 9-pin raster PPD. Requires /usr/lib/cups/filter/rastertoepson.
   Includes Continuous Form 3-Ply 9.5 x 5.5 inch (24 x 14 cm) bill paper size:
     5.5x9.5Rotated (684 x 396 pt, ImageableArea: 18 18 666 378)

Before installation, on the Armbian box run:
  ls -l /usr/lib/cups/filter/rastertogutenprint.5.3
  ls -l /usr/lib/cups/filter/rastertoepson
  /usr/sbin/lpinfo -v

Install PPDs:
  sudo install -d -m 755 /usr/local/share/ppd/epson
  sudo install -m 644 Epson-L3210-Gutenprint-CMYK.ppd /usr/local/share/ppd/epson/
  sudo install -m 644 Epson-LQ-2190-Generic24pin.ppd /usr/local/share/ppd/epson/
  sudo install -m 644 Epson-LX-310-Generic9pin.ppd /usr/local/share/ppd/epson/
  cupstestppd /usr/local/share/ppd/epson/*.ppd

Add queues using each printer's exact URI from /usr/sbin/lpinfo -v and a UNIQUE -D description
(duplicate -D descriptions cause Avahi/Bonjour "Local name collision" and hide the printer):
  sudo lpadmin -p Epson_L3210 -E -D "Epson L3210" -v 'DEVICE_URI_L3210' \
    -P /usr/local/share/ppd/epson/Epson-L3210-Gutenprint-CMYK.ppd \
    -o PageSize=A4 -o media=A4 -o ColorModel=RGB
  sudo lpadmin -p Epson_LQ2190 -E -D "Epson LQ-2190" -v 'DEVICE_URI_LQ2190' \
    -P /usr/local/share/ppd/epson/Epson-LQ-2190-Generic24pin.ppd
  sudo lpadmin -p Epson_LX310 -E -D "Epson LX-310" -v 'DEVICE_URI_LX310' \
    -P /usr/local/share/ppd/epson/Epson-LX-310-Generic9pin.ppd \
    -o PageSize=5.5x9.5Rotated

Client Notes:
  - macOS: Add printer via AirPrint / IPP (do NOT select Generic PostScript Printer,
    which defaults to monochrome and sends oversized PostScript).
  - Windows SMB: Add explicit [QueueName] share blocks in /etc/samba/smb.conf if
    browsing via \\SERVER_IP. PPD files are also shared at \\SERVER_IP\ppd.
