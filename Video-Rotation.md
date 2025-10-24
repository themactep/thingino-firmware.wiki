<html><head></head><body><h1>Video Rotation in Thingino</h1>

<p>Video rotation is a software-based feature available in Thingino with limited platform support. Currently, rotation functionality is only available on T31 platform devices.</p>
<h2>Platform Support</h2>

Platform | Support Status
-- | --
T31 | ✅ Supported (Limited)
Xburst 2 | 🔄 Planned
Others | ❌ Not supported


<p><strong>Note:</strong> Full support is planned for Xburst 2 targets in the future.</p>
<h2>Configuration</h2>
<p>Video rotation can be manually enabled by editing the Prudynt configuration file.</p>
<h3>Configuration Parameters</h3>
<pre><code class="language-yaml">rotation
  Default: 0
  Options: 
    - 0: No rotation
    - 1: 90 degrees clockwise
    - 2: 270 degrees clockwise (90 degrees counter-clockwise)
  Description: Software rotation of the video stream
</code></pre>
<p>⚠️ <strong>Important:</strong> Rotation is ONLY supported on T31 platform</p>
<h2>Technical Requirements</h2>
<h3>Memory Requirements</h3>
<ul>
<li>Video rotation is performed in software by the Ingenic <code>libimp</code> library</li>
<li><strong>Increased RMEM required:</strong> You must increase <code>rmem</code> allocation to accommodate the rotation processing</li>
<li><strong>Minimum RAM:</strong> Rotation does not perform well on SoCs with less than 128MB of memory</li>
</ul>
<h3>Resolution Alignment</h3>
<ul>
<li>The rotated resolution must be <strong>16-bit aligned</strong></li>
<li>This alignment requirement is critical for proper operation</li>
</ul>
<h2>Limitations</h2>
<ol>
<li>Software-based rotation (not hardware accelerated)</li>
<li>Increased memory consumption</li>
<li>Performance impact on lower-spec devices</li>
<li>Limited to T31 platform currently</li>
<li>Not recommended for devices with &lt; 128MB RAM</li>
</ol>
<h2>Troubleshooting</h2>
<p>If rotation is not working properly, verify:</p>
<ul>
<li>Your device uses the T31 platform</li>
<li>Sufficient RMEM allocation</li>
<li>Minimum 128MB system memory</li>
<li>Resolution is 16-bit aligned after rotation</li>
</ul></body></html>