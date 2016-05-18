<dl>
  <dt>mv_allowDownload</dt>
  <dd>
    Valid values: "1", "0"<br>
    Default value: "1"
  </dd>
  <dd>
    Enable / Disable Downloads. If you turn this off, the download popup will not appear and you will not be asked wether a file should be downloaded.
  </dd>

  <dt>mv_slowrefresh</dt>
  <dd>
    Valid values: >= 0<br>
    Default value: "3"
  </dd>
  <dd>
    Number of requests on a serverlist refresh sent per second to servers in the list. Some providers filter packets on a high number of requests to a lot of different IP addresses in a short time. (e.g. two major ISPs in Germany: "Kabel Deutschland", "Kabel BW")
  </dd>

  <dt>mv_nameShadows</dt>
  <dd>
    Valid values: "0", "1", "2"<br>
    Default value: "2"
  </dd>
  <dd>
    0: no name shadows at all.<br>
    1: name shadows enabled on every version.<br>
    2: name shadows enabled in 1.02 mode.
  </dd>

  <dt>mv_consoleShiftRequirement</dt>
  <dd>
    Valid values: "0", "1", "2"<br>
    Default value: "1"
  </dd>
  <dd>
    0: shift is not required to open/close the console.<br>
    1: shift is required to open the console but not to close it.<br>
    2: shift is required to both, open and to close the console.
  </dd>

  <dt>mv_saberGlow</dt>
  <dd>
    Valid values: "0", "1"<br>
    Default value: "1"
  </dd>
  <dd>
    Enable / Disable dynamic glow on saber shaders. Turn off if it breaks your custom saber model.
  </dd>
</dl>