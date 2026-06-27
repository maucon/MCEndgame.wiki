<html><body>
<!--StartFragment--><html><head></head><body><h1>Analytics</h1>
<p>YourMod collects anonymous gameplay events to help us understand how the mod is being played and improve the experience.</p>
<h2>What is collected</h2>
<p>No personal data is collected. All data is tied to a randomly generated session ID that is discarded when the game closes.</p>

Event | Data
-- | --
Dungeon Join | Dungeon level, gamemode, armor, hotbar, offhand
Player Death | Dungeon level, armor, hotbar, offhand, active effects, killer entity and equipment


<p>Every event also includes your mod version and a timestamp.</p>
<h2>Why</h2>
<p>We use this data to:</p>
<ul>
<li>Balance dungeon difficulty based on real player loadouts</li>
<li>Identify which mod versions are in use</li>
<li>Understand common causes of death</li>
</ul>
<h2>How to disable</h2>
<p>Open <code>config/yourmod.json</code> and set <code>enableAnalytics</code> to <code>false</code>:</p>
<pre><code class="language-json">{
  "enableAnalytics": false
}
</code></pre>
<p>The file is created automatically on first launch. Changes take effect on the next game start.</p></body></html><!--EndFragment-->
</body>
</html>