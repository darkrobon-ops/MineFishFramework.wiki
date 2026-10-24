<html>
<head>
	
	<title></title>
	<meta name="generator" content="LibreOffice 26.8.1.1 (Windows)"/>
	<style type="text/css">
		@page { size: 8.5in 11in; margin: 0.79in }
		th p { font-weight: bold; text-align: center; orphans: 0; widows: 0; background: transparent }
		td p { orphans: 0; widows: 0; background: transparent }
		h3 { margin-top: 0.1in; margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h3.western { font-family: "Liberation Sans", sans-serif; font-weight: bold; font-size: 14pt }
		h3.cjk { font-size: 14pt; font-family: "Microsoft YaHei"; font-weight: bold }
		h3.ctl { font-family: "Lucida Sans"; font-size: 14pt; font-weight: bold }
		h2 { margin-top: 0.14in; margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h2.western { font-family: "Liberation Sans", sans-serif; font-weight: bold; font-size: 16pt }
		h2.cjk { font-size: 16pt; font-family: "Microsoft YaHei"; font-weight: bold }
		h2.ctl { font-family: "Lucida Sans"; font-size: 16pt; font-weight: bold }
		pre { background: transparent }
		pre.western { font-family: "Liberation Mono", monospace; font-size: 10pt }
		pre.cjk { font-size: 10pt; font-family: "NSimSun", monospace }
		pre.ctl { font-family: "Liberation Mono", monospace; font-size: 10pt }
		h1 { margin-bottom: 0.08in; background: transparent; page-break-after: avoid }
		h1.western { font-family: "Liberation Sans", sans-serif; font-weight: bold; font-size: 18pt }
		h1.cjk { font-size: 18pt; font-family: "Microsoft YaHei"; font-weight: bold }
		h1.ctl { font-family: "Lucida Sans"; font-size: 18pt; font-weight: bold }
		p { line-height: 115%; margin-bottom: 0.1in; background: transparent }
	</style>
</head>
<body lang="en-US" link="#000080" vlink="#800000" dir="ltr"><h1 class="western">
Content pack author guide</h1>
<p>Use <font face="Liberation Mono, monospace">EditData</font> on
<font face="Liberation Mono, monospace"><b>Mods/DarkRobon.MineFishFramework/Pools</b></font>.
This is a dictionary of pool IDs to rules. Default pool IDs are <font face="Liberation Mono, monospace">20</font>,
<font face="Liberation Mono, monospace">60</font>, and <font face="Liberation Mono, monospace">100</font>.
Their <font face="Liberation Mono, monospace">Fish</font> lists are
keyed by <font face="Liberation Mono, monospace">Id</font>; built-in
IDs are <font face="Liberation Mono, monospace">Stonefish</font>,
<font face="Liberation Mono, monospace">IcePip</font>, <font face="Liberation Mono, monospace">LavaEel</font>,
and <font face="Liberation Mono, monospace">CaveJelly</font>.</p>
<p>Declare a Content Patcher pack with a required dependency on
<font face="Liberation Mono, monospace">DarkRobon.MineFishFramework</font>;
see the complete <font face="Liberation Mono, monospace">examples/[CP]
Example Mine Fishing</font> pack. The example uses Content Patcher
2.0.0 or later.</p>
<h2 class="western">Change an existing catch</h2>
<p>Change only the Lava Eel's base chance on floor 100:</p>
<pre class="western" style="margin-bottom: 0.2in; background: #e1e1e1">{<br/>
  &quot;Action&quot;: &quot;EditData&quot;,<br/>
  &quot;Target&quot;: &quot;Mods/DarkRobon.MineFishFramework/Pools&quot;,<br/>
  &quot;TargetField&quot;: [&quot;100&quot;, &quot;Fish&quot;],<br/>
  &quot;Fields&quot;: {<br/>
    &quot;LavaEel&quot;: { &quot;Chance&quot;: 0.1 }<br/>
  }<br/>
}</pre><p>
Fishing-level, distance and equipment bonuses still apply. For a
fixed 10% chance, also set <font face="Liberation Mono, monospace">ChanceBoostPerFishingLevel</font>,
<font face="Liberation Mono, monospace">ChanceBoostPerWaterDepth</font>,
<font face="Liberation Mono, monospace">CuriosityLureBuff</font>,
<font face="Liberation Mono, monospace">SpecificBaitBuff</font>, and
<font face="Liberation Mono, monospace">ChanceBoostPerLuckLevel</font>
to <font face="Liberation Mono, monospace">0</font>, and
<font face="Liberation Mono, monospace">SpecificBaitMultiplier</font>
to <font face="Liberation Mono, monospace">1</font>.</p>
<h2 class="western">Add or remove catches</h2>
<p>Add a uniquely named catch and remove Cave Jelly from floor 100:</p>
<pre class="western" style="margin-bottom: 0.2in; background: #e1e1e1">{<br/>
  &quot;Action&quot;: &quot;EditData&quot;,<br/>
  &quot;Target&quot;: &quot;Mods/DarkRobon.MineFishFramework/Pools&quot;,<br/>
  &quot;TargetField&quot;: [&quot;100&quot;, &quot;Fish&quot;],<br/>
  &quot;Entries&quot;: {<br/>
    &quot;YourName.YourPack_Carp&quot;: {<br/>
      &quot;Id&quot;: &quot;YourName.YourPack_Carp&quot;,<br/>
      &quot;ItemId&quot;: &quot;(O)142&quot;,<br/>
      &quot;Chance&quot;: 0.2,<br/>
      &quot;IgnoreFishDataRequirements&quot;: true,<br/>
      &quot;Precedence&quot;: 50<br/>
    },<br/>
    &quot;CaveJelly&quot;: null<br/>
  }<br/>
}</pre><p>
Use fully qualified item IDs, including for custom fish. A fish's
owning mod must define the item in normal game data; this framework
registers catch rules, not new item types.</p>
<h3 class="western">Modded fish</h3>
<p>If a fish mod defines an item with <font face="Liberation Mono, monospace">Data/Objects</font>
key <font face="Liberation Mono, monospace">ExampleAuthor.FishMod_CaveTrout</font>,
reference <font face="Liberation Mono, monospace"><b>(O)ExampleAuthor.FishMod_CaveTrout</b></font>
as <font face="Liberation Mono, monospace">ItemId</font>. Use the
actual data key supplied by that mod, not the fish's translated
display name. For example:</p>
<pre class="western" style="margin-bottom: 0.2in; background: #e1e1e1">{<br/>
  &quot;Action&quot;: &quot;EditData&quot;,<br/>
  &quot;Target&quot;: &quot;Mods/DarkRobon.MineFishFramework/Pools&quot;,<br/>
  &quot;TargetField&quot;: [&quot;60&quot;, &quot;Fish&quot;],<br/>
  &quot;Entries&quot;: {<br/>
    &quot;YourName.YourPack_CaveTrout&quot;: {<br/>
      &quot;Id&quot;: &quot;YourName.YourPack_CaveTrout&quot;,<br/>
      &quot;ItemId&quot;: &quot;(O)ExampleAuthor.FishMod_CaveTrout&quot;,<br/>
      &quot;Chance&quot;: 0.15,<br/>
      &quot;Precedence&quot;: 10<br/>
    }<br/>
  }<br/>
}</pre><p>
This is a placeholder ID, not a bundled fish. Add a required
dependency on the actual fish mod in your pack's <font face="Liberation Mono, monospace">manifest.json</font>,
alongside this framework. For an optional integration, use Content
Patcher's <font face="Liberation Mono, monospace">HasMod</font>
condition instead. Leave <font face="Liberation Mono, monospace">IgnoreFishDataRequirements</font>
false/omitted to retain the fish mod's normal time/weather/skill and
native chance checks; set it true to make your mine entry control
those requirements. All players catching a modded fish need its
owning item mod.</p>
<p>Lower <font face="Liberation Mono, monospace">Precedence</font> is
checked first. Entries at equal precedence are shuffled per cast.
Each explicit entry is rolled once until one succeeds: these are
<b>sequential probabilities, not relative weights</b>. A 10% first
entry followed by a 20% second entry gives the second an 18% overall
chance before other requirements. <font face="Liberation Mono, monospace">MoveEntries</font>
doesn't override precedence/shuffling.</p>
<p>Floor 100 checks Lava Eel, then Cave Jelly, then trash. To remove
inherited fish such as Ghostfish on floors 20/60, use
<font face="Liberation Mono, monospace">ExcludedItemIds</font>.</p>
<h2 class="western">Replace a complete table</h2>
<p>Replace only floor 100's fish list, allowing a guaranteed Carp
even with a training rod:</p>
<pre class="western" style="margin-bottom: 0.2in; background: #e1e1e1">{<br/>
  &quot;Action&quot;: &quot;EditData&quot;,<br/>
  &quot;Target&quot;: &quot;Mods/DarkRobon.MineFishFramework/Pools&quot;,<br/>
  &quot;Fields&quot;: {<br/>
    &quot;100&quot;: {<br/>
      &quot;AllowTrainingRod&quot;: true,<br/>
      &quot;Fish&quot;: [<br/>
        {<br/>
          &quot;Id&quot;: &quot;YourName.YourPack_OnlyCarp&quot;,<br/>
          &quot;ItemId&quot;: &quot;(O)142&quot;,<br/>
          &quot;Chance&quot;: 1,<br/>
          &quot;IgnoreFishDataRequirements&quot;: true,<br/>
          &quot;CanUseTrainingRod&quot;: true<br/>
        }<br/>
      ],<br/>
      &quot;Fallback&quot;: &quot;Trash&quot;<br/>
    }<br/>
  }<br/>
}</pre><p>
When <font face="Liberation Mono, monospace">IgnoreFishDataRequirements</font>
is false, native <font face="Liberation Mono, monospace">Data/Fish</font>
requirements and its additional probability roll still apply. <font face="Liberation Mono, monospace">Chance:
1</font> alone therefore doesn't guarantee a catch. Position,
explicit skill/condition checks, catch limits and training-rod
restrictions still apply when <font face="Liberation Mono, monospace">IgnoreFishDataRequirements</font>
is true.</p>
<h2 class="western">Add floors or ranges</h2>
<p>This rule first offers an extra catch, then falls through to the
original mine fishing code:</p>
<pre class="western" style="margin-bottom: 0.2in; background: #e1e1e1">{<br/>
  &quot;Action&quot;: &quot;EditData&quot;,<br/>
  &quot;Target&quot;: &quot;Mods/DarkRobon.MineFishFramework/Pools&quot;,<br/>
  &quot;Entries&quot;: {<br/>
    &quot;YourName.YourPack_UpperMines&quot;: {<br/>
      &quot;MinFloor&quot;: 1,<br/>
      &quot;MaxFloor&quot;: 39,<br/>
      &quot;Priority&quot;: 10,<br/>
      &quot;Fish&quot;: [<br/>
        {<br/>
          &quot;Id&quot;: &quot;YourName.YourPack_ExtraCarp&quot;,<br/>
          &quot;ItemId&quot;: &quot;(O)142&quot;,<br/>
          &quot;Chance&quot;: 0.1,<br/>
          &quot;IgnoreFishDataRequirements&quot;: true<br/>
        }<br/>
      ],<br/>
      &quot;Fallback&quot;: &quot;Vanilla&quot;<br/>
    }<br/>
  }<br/>
}</pre><p>
It doesn't add water to floors. Priority <font face="Liberation Mono, monospace">10</font>
makes the range rule win over the built-in floor 20 rule. Only <b>one
pool</b> is selected: highest priority, then narrowest floor range,
then pool key in ordinal order. A false pool condition lets the next
matching rule apply. Separate rules aren't merged; multiple packs can
add distinct catch IDs to the same pool instead.</p>
<p>New rules default to floors 1–120. Set higher bounds explicitly
to target Skull Cavern; its first floor has mine level 121.</p>
<h2 class="western">Pool fields</h2>

Field | Default | Meaning
-- | -- | --
Enabled | true | Skip this rule if false. Disabling/deleting a default rule 				restores original behavior unless another rule matches.
MinFloor, MaxFloor | 1, 120 | Inclusive MineShaft.mineLevel 				bounds.
Priority | 0 | Higher values win.
MineArea | null | Optional getMineArea() 				filter, using game area codes rather than floor numbers. Usually 				omit.
Condition | null | Game state query checked against the actual mine and angler every 				cast.
AllowTrainingRod | false | If false, training rods immediately use this pool's trash 				fallback. If true, individual entry restrictions apply.
Fish | [] | Explicit catches checked before fallback.
Fallback | "Trash" | Trash, 				LocationData, or 				Vanilla.
IncludeDefaultFish | true | Include Data/Locations 				→ Default when 				falling back to LocationData.
IncludeMineFish | true | Include Data/Locations 				→ UndergroundMine 				when falling back to LocationData.
ExcludedItemIds | [] | Fully qualified IDs rejected from explicit/inherited entries. 				Doesn't filter the guaranteed trash fallback or original-code 				Vanilla fallback.
TrashItemIds | (O)167 through 				(O)172 | Non-empty list of literal object IDs, sampled uniformly for 				guaranteed fallback. Item queries aren't supported here.


<p><br/>
<br/>

</p>
<p>These entries use <font face="Liberation Mono, monospace">SpecificBaitMultiplier:
1</font> and ignore <font face="Liberation Mono, monospace">Data/Fish</font>
requirements, like vanilla mines. Floor 100 Cave Jelly has a .05
chance plus .05 per luck buff level, rolled after Lava Eel fails.
Daily luck doesn't affect that default jelly entry.</p>
<h2 class="western">Reload and errors</h2>
<p>Content Patcher invalidations clear the framework cache. After
editing <font face="Liberation Mono, monospace">content.json</font>,
use <font face="Liberation Mono, monospace">patch reload
YourName.YourPack</font>. <font face="Liberation Mono, monospace">mff_reload</font>
invalidates the custom asset but doesn't reread CP files. <font face="Liberation Mono, monospace">mff_pools</font>
shows the selected rule.</p>
<p>Invalid bounds/null lists/empty fallback lists skip the pool with
a warning. Invalid item queries/catch-resolution errors are logged
once per entry until invalidation. An unreadable asset or unexpected
resolver failure uses original mine fishing. The framework writes no
custom save data.</p>
<p><br/>
<br/>

</p>
</body>
</html>