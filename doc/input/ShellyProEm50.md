# Using a Shelly PRO EM-50 as the input source

To use a Shelly PRO EM-50 as an input source, set up the `uni-meter.conf` file as follows

```hocon
uni-meter {
  output = "uni-meter.output-devices.shelly-pro3em"
  
  input = "uni-meter.input-devices.shelly-proem"

  input-devices {
    shelly-proem {
      url = "<shelly-proem-url>"
    }
  }
}
```

Replace the `<shelly-proem-url>` placeholder with the actual URL of your Shelly PRO EM-50 device.

