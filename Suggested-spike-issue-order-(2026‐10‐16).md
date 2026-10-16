### Suggested order

1. #1, JPEG export. Items 1–8 can be done in a day. Item 9 (the print) can run alongside the other spikes.
1. #3 and #4, the EXIF/Photo Picker and gal spikes. They are small, independent of #1, and both use the same exif_spike app. Do them together in one sitting. #3 matters because ADR-0004 stores the capture date, and the date may turn out to be nullable. #3 is the bigger of the two, since it also covers the 50 MP and bulk-import tests that decide whether the isolate downscale in ADR-0004 stays.
1. #5, the background-service spike. Its own text says to run it after the app skeleton exists and #1 has settled the render path. It's also the largest and the riskiest.
1. #2, printer calibration. Don't build it. Make the decision after #1 item 9, then close it or write an ADR.

### Two things to know

- #1 has a doc-cleanup section that isn't blocked by the spike, covering the layout_core → sheet_engine rename and the isolate claim at ADR-0001:14. It can go in a separate small PR now.
- #3 and #4 are cheap to do together, but doing them before #1 doesn't unblock anything. I'd only put them first if you want quick wins while waiting on the printer for #1.
