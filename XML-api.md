```
<pack>
	<meta id="PACK_ID"
		  icon="PACK_ICON" 
                  name="PACK_NAME" 
                  displayName="PACK_DISPLAY_NAME" 
                  author="PACK_AUTHOR">
		  <description>
		  PACK_DESCRIPTION
		  </description>
	</meta>
    <groups>
        <group id="GROUP_ID" name="GROUP_NAME/>
        ...
    </groups>
	<presets>
		<preset id="PRESET_ID" group="GROUP_ID" 
                type="PRESET_TYPE" name="PRESET_MACHINE_NAME" assets="ASSETS_DIRECTORY"
                bank="PRESET_BANK">
                <patch>
                    <mixer eqBass="0" eqMid="0.5" eqHigh="1" stereoWidth="0" delaySend="0.5" reverbSend="0.5" volume="1.5"/>
                </patch>
                    <channel name="CHANNEL_NAME"/>
                   ... 0..8
                   </channel>
          </preset>
</pack>
```






