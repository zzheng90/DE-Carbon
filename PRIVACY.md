<p><b>DE-Carbon — Publisher Privacy Policy</b> (effective 2026-08-30)</p>
<p>DE-Carbon runs entirely on the user's computer inside Autodesk Revit. <b>The publisher
operates no server and does not collect, store, or transmit any personal data. There is
no analytics, tracking, or telemetry.</b></p>
<p><b>Read from the model:</b> material names and modelled volumes, and element-type,
family and category names and counts — held in memory, shown in a table, discarded on
close. The plugin is read-only: no geometry, sheets, project or client data, or file
paths are read, and the model is never modified.</p>
<p><b>Sent to external services chosen by the user:</b></p>
<ul>
<li><b>OEKOBAUDAT API</b> (oekobaudat.de): search keywords derived from material/type
names, in German and English.</li>
<li><b>The user's own LLM endpoint</b> (OpenAI- or Anthropic-compatible; the user
supplies the API key): material, type, family and category names, modelled quantities
and units, and candidate EPD product names. No model geometry, project/client data, or
Autodesk account details. The publisher never proxies or sees this traffic; the chosen
provider processes it under its own terms.</li>
<li><b>Autodesk entitlement service</b> (paid version only): the signed-in Autodesk user
id and app id, for licence validation. The trial does not make this call.</li>
</ul>
<p><b>Stored locally only</b> (never sent to the publisher), under
%APPDATA%\DE-Carbon\: the config file (LLM provider, the user's own API key, model,
optional endpoint URL, optional licence key) and a licence-check cache (Autodesk user id,
result, timestamp; kept 21 days for offline use). Deleting this folder removes all local
data.</p>
<p><b>The publisher does not</b> run servers or accounts, collect names/emails/IP
addresses/usage data, use crash reporting, advertising, cookies or tracking, or sell or
share user data.</p>
<p>Questions: <a href="mailto:ttyzzy@gmail.com">ttyzzy@gmail.com</a> or
<a href="https://github.com/zzheng90/DE-Carbon">github.com/zzheng90/DE-Carbon</a> (Issues).</p>
