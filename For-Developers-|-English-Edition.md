<h1><strong>Using the <code>DrawCensorEffect</code> Function from Censor Faces</strong></h1>
<p><strong>(Updated for <code>my_addon</code> v1.1 Release Build)</strong></p>
<p>This guide explains how to integrate the <code>DrawCensorEffect</code> function from the <strong>Censor Faces</strong> addon into your Garry’s Mod project, including the new <strong>face-only censorship</strong> feature.</p>
<hr>
<h2><strong>🆕 What's New in v1.1 (2025.06.17 Release Build)</strong></h2>
<p>Two new elements were introduced in the latest build:</p>
<ul>
<li>
<p><code>censor_faces_only</code> (parameter): New argument passed to <code>DrawCensorEffect</code> to apply censorship <strong>only to character faces</strong>.</p>
</li>
<li>
<p><code>local censor_faces_only = 1</code>: Local flag controlling whether censorship targets full body or just the face.</p>
</li>
</ul>
<p>These changes give more precise control over how censorship is applied to NPCs.</p>
<hr>
<h2><strong>How It Works</strong></h2>
<p>The updated script performs these tasks:</p>
<ol>
<li>
<p><strong>Checks if the Censor Faces addon is loaded</strong></p>
</li>
<li>
<p><strong>Automatically applies censorship to nearby NPCs</strong></p>
</li>
<li>
<p><strong>Allows manual censorship through a console command</strong></p>
</li>
<li>
<p><strong>Supports face-only censorship via new parameter</strong></p>
</li>
</ol>
<hr>
<h2><strong>Code Overview (v1.1)</strong></h2>
<h3>✅ 1. Initialization and Addon Check</h3>
<pre><code class="language-lua">hook.Add("Initialize", "ExternalCensorExample_Initialize", function()
    if _G.DrawCensorEffect then
        print("[Censor Faces] External module loaded successfully")
    else
        print("[Censor Faces] Error: Main module not found!")
        return
    end
end)
</code></pre>
<h3>✅ 2. Local Configuration (With New Option)</h3>
<pre><code class="language-lua">local local_censor_size = 64  -- Size of the mosaic effect
local local_censor_effect = "mosaic"  -- Censoring style
local local_new_size_handler = false  -- Advanced size handling toggle
local censor_faces_only = 1  -- 🆕 NEW: Apply effect only to faces
</code></pre>
<h3>✅ 3. Core Function: <code>ApplyCensorship(npc)</code></h3>
<p>Encapsulates the censoring logic for reuse:</p>
<pre><code class="language-lua">local function ApplyCensorship(npc)
    if not _G.DrawCensorEffect then return end

    local tex = GetRenderTargetEx("Unrecord_CensorFaces_RT_" .. (ScrH() / 8), 
        (ScrH() / 8) * ScrW() / ScrH(), 
        ScrH() / 8, 
        RT_SIZE_DEFAULT, 
        MATERIAL_RT_DEPTH_NONE, 
        0, 
        CREATERENDERTARGETFLAGS_UNFILTERABLE_OK,
        IMAGE_FORMAT_DEFAULT)

    if not tex then return end

    render.CopyRenderTargetToTexture(tex)

    _G.DrawCensorEffect(
        npc,                     -- Entity to censor
        false,                   -- is_player
        false,                   -- is_local_player
        local_censor_effect,     -- Effect type
        local_censor_size,       -- Size of the censor
        1.15,                    -- Blur scale
        tex,                     -- Render target texture
        local_new_size_handler,  -- Use new size handling
        censor_faces_only        -- 🆕 Only censor the face
    )
end
</code></pre>
<hr>
<h3>✅ 4. Automatic Real-Time Censorship</h3>
<pre><code class="language-lua">hook.Add("PostDrawTranslucentRenderables", "ExternalCensorExample_NPCCensor", function()
    if not _G.DrawCensorEffect then return end

    for _, npc in ipairs(ents.FindByClass("npc_*")) do
        if npc:GetPos():Distance(LocalPlayer():GetPos()) &lt; 5000 then
            ApplyCensorship(npc)
        end
    end
end)
</code></pre>
<hr>
<h3>✅ 5. Manual Censorship Command</h3>
<pre><code class="language-lua">concommand.Add("censor_all_npcs", function()
    if not _G.DrawCensorEffect then 
        print("[Censor Faces] Error: Main module not found!")
        return 
    end

    print("[Censor Faces] Applying censorship to all NPCs...")

    local dscale = ScrH() / 8
    local tex = GetRenderTarget("Unrecord_CensorFaces_RT_"..dscale, dscale * ScrW() / ScrH(), dscale)

    hook.Add("RenderScreenspaceEffects", "CustomNPCCensor", function()
        render.CopyRenderTargetToTexture(tex)

        for _, npc in ipairs(ents.FindByClass("npc_*")) do
            ApplyCensorship(npc)
        end
    end)

    timer.Simple(5, function()
        hook.Remove("RenderScreenspaceEffects", "CustomNPCCensor")
        print("[Censor Faces] Custom NPC censorship ended.")
    end)
end)
</code></pre>
<hr>
<h2><strong>Usage Guide</strong></h2>
<h3>✅ Script Installation</h3>
<ul>
<li>
<p>Place the updated <code>my_code.lua</code> file inside your addon at:</p>
<pre><code>lua/autorun/client/my_code.lua
</code></pre>
</li>
<li>
<p>Confirm <strong>Censor Faces</strong> addon is installed and active.</p>
</li>
</ul>
<h3>✅ Automatic NPC Censorship</h3>
<ul>
<li>
<p>The script will auto-censor NPCs within a 5000-unit radius of the player in real time.</p>
</li>
</ul>
<h3>✅ Manual Censorship Command</h3>
<ul>
<li>
<p>Open the developer console (<code>~</code>)</p>
</li>
<li>
<p>Enter:</p>
<pre><code>censor_all_npcs
</code></pre>
</li>
<li>
<p>All NPCs will be censored for 5 seconds.</p>
</li>
</ul>
<h3>✅ Enable Face-Only Censorship (Optional)</h3>
<ul>
<li>
<p>Make sure this setting is active in the script:</p>
<pre><code class="language-lua">local censor_faces_only = 1
</code></pre>
</li>
<li>
<p>This ensures only <strong>NPC faces</strong> are censored (not the whole body).</p>
</li>
</ul>
<hr>
<h2>✅ Summary</h2>

Feature | Supported
-- | --
Automatic NPC Censorship | ✅
Manual Censorship Command | ✅
Face-only Censorship | ✅ (NEW)


<hr>
<h2>📦 <code>my_addon</code> - Version 1.1 (Release Build)</h2>
<pre><code>Author: diopop1  
Build: 1.1 Release Build
Date: 2025.06.17  

Changelog:
* Added `censor_faces_only` param for face-specific censorship.
* Modularized effect application using `ApplyCensorship(npc)`.
</code></pre>
<hr>

[Basic example v1.1.zip](https://github.com/user-attachments/files/20777764/Basic.example.zip)

