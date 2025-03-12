# **Using the `DrawCensorEffect` Function from Censor Faces**  

This example demonstrates how to use the `DrawCensorEffect` function from the **Censor Faces** addon to censor NPCs in Garry’s Mod.  

---

## **How It Works**  

This script performs three main tasks:  

1. **Checks if the Censor Faces addon is loaded**  
   - During initialization, it checks whether the global function `_G.DrawCensorEffect` exists.  
   - If the function is found, the script continues execution; otherwise, it prints an error message.  

2. **Automatically applies censorship to NPCs**  
   - Uses the `PostDrawTranslucentRenderables` hook, which is called after translucent objects are rendered.  
   - Iterates through all NPCs on the map and applies censorship if they are within 5000 units of the player.  

3. **Allows manual censorship using the `censor_all_npcs` command**  
   - Creates a console command (`censor_all_npcs`) that can be executed manually.  
   - Starts a `RenderScreenspaceEffects` hook that censors all NPCs for 5 seconds.  

---

## **Code Breakdown**  

### **1. Checking for Censor Faces**  

```lua
hook.Add("Initialize", "ExternalCensorExample_Initialize", function()
    if _G.DrawCensorEffect then
        print("[Censor Faces] External module loaded successfully")
    else
        print("[Censor Faces] Error: Main module not found!")
        return
    end
end)
```
This code:  
- Waits for the game to initialize (`Initialize` hook).  
- Checks if the global function `_G.DrawCensorEffect` exists.  
- If the function is missing, it prints an error and stops execution.  

### **2. Automatic NPC Censorship**  

```lua
hook.Add("PostDrawTranslucentRenderables", "ExternalCensorExample_NPCCensor", function()
    if not _G.DrawCensorEffect then return end
    
    local local_censor_size = 64
    local local_censor_effect = "mosaic"
    local local_new_size_handler = false

    for _, npc in ipairs(ents.FindByClass("npc_*")) do
        if npc:GetPos():Distance(LocalPlayer():GetPos()) < 5000 then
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
                npc,
                false,
                false,
                local_censor_effect,
                local_censor_size,
                1.15,
                tex,
                local_new_size_handler
            )
        end
    end
end)
```

**How It Works:**  
- Inside the `PostDrawTranslucentRenderables` hook, it searches for all NPCs.  
- If an NPC is within 5000 units of the player, censorship is applied.  
- `DrawCensorEffect` is called with local parameters:  
  - `local_censor_size` – size of the mosaic effect.  
  - `local_censor_effect` – type of effect (e.g., `"mosaic"`).  
  - `local_new_size_handler` – flag for using an alternative size handling method.  

### **3. Manually Triggering NPC Censorship**  

```lua
concommand.Add("censor_all_npcs", function()
    if not _G.DrawCensorEffect then 
        print("[Censor Faces] Error: Main module not found!")
        return 
    end

    print("[Censor Faces] Applying censorship to all NPCs...")

    local local_censor_size = 64
    local local_censor_effect = "mosaic"
    local local_new_size_handler = false

    local dscale = ScrH() / 8
    local tex = GetRenderTarget("Unrecord_CensorFaces_RT_"..dscale, dscale * ScrW() / ScrH(), dscale)

    hook.Add("RenderScreenspaceEffects", "CustomNPCCensor", function()
        render.CopyRenderTargetToTexture(tex)

        for _, npc in ipairs(ents.FindByClass("npc_*")) do
            _G.DrawCensorEffect(
                npc,
                false,
                false,
                local_censor_effect,
                local_censor_size,
                1.15,
                tex,
                local_new_size_handler
            )
        end
    end)

    timer.Simple(5, function()
        hook.Remove("RenderScreenspaceEffects", "CustomNPCCensor")
        print("[Censor Faces] Custom NPC censorship ended.")
    end)
end)
```

**How It Works:**  
- Defines the console command `censor_all_npcs`.  
- Creates a temporary hook (`RenderScreenspaceEffects`) to apply censorship.  
- Censorship lasts for 5 seconds before the hook is removed.  

---

## **How to Use**  

### **1. Adding the Script**  
- Place this script in your addon’s `lua` folder, inside `autorun/client/`.  
- Ensure the **Censor Faces** addon is installed and running.  

### **2. Enabling Automatic Censorship**  
- The script will automatically censor NPCs within 5000 units of the player.  

### **3. Manually Censoring NPCs**  
- Open the developer console (`~` key).  
- Type:  
  ```
  censor_all_npcs
  ```
- This will apply censorship to all NPCs for 5 seconds.  

---

Now your addon can integrate with **Censor Faces** and dynamically apply censorship! 🚀

[Basic example.zip](https://github.com/user-attachments/files/19213180/my_addon.zip)
