# RPC Ordinals

Read from the client's RPC name table at `0x01409524`. The table has 342 entries; entry 0 is the
string `RPC-CALL` and is not an RPC, so the wire ordinal is the table index minus one. The server
uses the same numbering in `Servers/Alpha10/SkySaga.Game/PacketId.cs`.

**Wire id** is the packet's first byte(s), in hex (see [Packet Format](Packet-Format#packet-id)).
RPCs with a decoded payload link to the page that describes them. RPCs 45
DebugRequestBasicGearLoadout and 47 DebugRequestPVPLoadout have no
sender in the 36731 client, and 94 HandInCQItems has neither a sender nor a
handler: only its name is left in the table.

| Ordinal | Wire id | Name |
|---:|---|---|
| 0 | `86` | [RPCQuitGame](Connection#quitgame-0) |
| 1 | `87` | [RPCSentErrorToClient](Connection#senterrortoclient-1) |
| 2 | `88` | [RPCShutdownMessage](Connection#shutdownmessage-2) |
| 3 | `89` | [RPCClientConnected](Connection#clientconnected-3) |
| 4 | `8A` | [RPCClientReadyToSync](Connection#clientreadytosync-4) |
| 5 | `8B` | [RPCClientReadyToPlay](Connection#clientreadytoplay-5) |
| 6 | `8C` | [RPCClientInitialSyncFinished](Connection#clientinitialsyncfinished-6) |
| 7 | `8D` | [RPCClientEntitiesSyncFinished](Connection#cliententitiessyncfinished-7) |
| 8 | `8E` | [RPCMapDefinition](Connection#mapdefinition-8) |
| 9 | `8F` | [RPCFrameTimeSyncCheck](Connection#frametimesynccheck-9) |
| 10 | `90` | [RPCResourceCheck](Connection#resourcecheck-10) |
| 11 | `91` | [RPCSetConnectionTimeout](Connection#setconnectiontimeout-11) |
| 12 | `92` | [RPCBeginSync](Connection#beginsync-12) |
| 13 | `93` | [RPCChunkSync](Connection#chunksync-13) |
| 14 | `94` | [RPCPartialChunkEditsSync](World-Edits) |
| 15 | `95` | [RPCRequestEquipInventoryItem](Client-RPCs#15-requestequipinventoryitem) |
| 16 | `96` | [RPCRequestUnEquipInventoryItem](Client-RPCs#16-requestunequipinventoryitem) |
| 17 | `97` | [RPCUISettingsSetGameplayCameraState](Client-RPCs#17-uisettingssetgameplaycamerastate) |
| 18 | `98` | [RPCUISettingsSetHotbarSlotItemSpec](Client-RPCs#18-uisettingssethotbarslotitemspec) |
| 19 | `99` | [RPCUISettingsSelectHotbarSlot](Client-RPCs#19-uisettingsselecthotbarslot) |
| 20 | `9A` | [RPCUISettingsSetMiniMapSettings](Client-RPCs#20-uisettingssetminimapsettings) |
| 21 | `9B` | [RPCUISettingsSetUISettings](Client-RPCs#21-uisettingssetuisettings) |
| 22 | `9C` | [RPCUISettingsSetControlSettings](Client-RPCs#22-uisettingssetcontrolsettings) |
| 23 | `9D` | [RPCSetEmoteBinding](Client-RPCs#23-setemotebinding) |
| 24 | `9E` | [RPCSetReportUrl](Server-RPCs#24-setreporturl) |
| 25 | `9F` | [RPCSetEndGameList](Server-RPCs#25-setendgamelist) |
| 26 | `A0` | [RPCSetMapRotationList](Server-RPCs#26-setmaprotationlist) |
| 27 | `A1` | [RPCSetUGCIslandListForFTUE](Server-RPCs#27-setugcislandlistforftue) |
| 28 | `A2` | [RPCSetSystemCharacterMap](Server-RPCs#28-setsystemcharactermap) |
| 29 | `A3` | [RPCRunActionList](Client-RPCs#29-runactionlist) |
| 30 | `A4` | [RPCEnteredGameplay](Client-RPCs#30-enteredgameplay) |
| 31 | `A5` | [RPCEndInteractionWithEntity](Devices-and-Interaction#interacting) |
| 32 | `A6` | [RPCUpdateVoxelDamage](Voxel-Damage#updatevoxeldamage-32) |
| 33 | `A7` | [RPCRemoveVoxelDamage](Voxel-Damage#removevoxeldamage-33) |
| 34 | `A8` | [RPCSetCurrentEmote](Client-RPCs#34-setcurrentemote) |
| 35 | `A9` | [RPCTeleportBegins](Worlds-and-Travel#client-side-leaving-a-world-for-another) |
| 36 | `AA` | [RPCKillOccurred](Health-and-Death#killoccurred-36) |
| 37 | `AB` | [RPCHitOccurred](Health-and-Death#hitoccurred-37) |
| 38 | `AC` | [RPCHealOccurred](Health-and-Death#healoccurred-38) |
| 39 | `AD` | [RPCIFellTooFar](Client-RPCs#39-ifelltoofar) |
| 40 | `AE` | [RPCEntityLanded](Client-RPCs#entitylanded-40) |
| 41 | `AF` | [RPCPlayerJoined](Server-RPCs#41-playerjoined-and-42-playerleft) |
| 42 | `B0` | [RPCPlayerLeft](Server-RPCs#41-playerjoined-and-42-playerleft) |
| 43 | `B1` | [RPCPlayerJoinedPvP](Server-RPCs#43-playerjoinedpvp) |
| 44 | `B2` | [RPCAlterActivePhaseByFactor](Server-RPCs#44-alteractivephasebyfactor) |
| 45 | `B3` | RPCDebugRequestBasicGearLoadout |
| 46 | `B4` | [RPCDebugRequestFinishTutorial](Client-RPCs#46-debugrequestfinishtutorial) |
| 47 | `B5` | RPCDebugRequestPVPLoadout |
| 48 | `B6` | [RPCCombatResult](Health-and-Death#combatresult-48) |
| 49 | `B7` | [RPCStopCharge](Server-RPCs#49-stopcharge) |
| 50 | `B8` | [RPCEventEffect](Server-RPCs#50-eventeffect) |
| 51 | `B9` | [RPCSetPlayerState](Client-RPCs#51-setplayerstate) |
| 52 | `BA` | [RPCSetPlayerMentalState](Client-RPCs#52-setplayermentalstate) |
| 53 | `BB` | [RPCSetCharacterCustomisationData](Client-RPCs#53-setcharactercustomisationdata) |
| 54 | `BC` | [RPCQueueRecipeOnEntity](Client-RPCs#54-queuerecipeonentity) |
| 55 | `BD` | [RPCCollectCraftedItemInSlot](Client-RPCs#55-collectcraftediteminslot) |
| 56 | `BE` | [RPCCraftingFailed](Server-RPCs#56-craftingfailed) |
| 57 | `BF` | [RPCDismantleFailed](Server-RPCs#57-dismantlefailed) |
| 58 | `C0` | [RPCNewResourceEncountered](Server-RPCs#58-newresourceencountered) |
| 59 | `C1` | [RPCInventoryItemDrop](Client-RPCs#59-inventoryitemdrop-and-60-inventoryitemdestroy) |
| 60 | `C2` | [RPCInventoryItemDestroy](Client-RPCs#59-inventoryitemdrop-and-60-inventoryitemdestroy) |
| 61 | `C3` | [RPCAssignCollectionResourcePickup](Resource-Pickups#rpcs) |
| 62 | `C4` | [RPCFinalizeCollectionResourcePickup](Resource-Pickups#rpcs) |
| 63 | `C5` | [RPCInventoryItemTransfer](Devices-and-Interaction#inventoryitemtransfer) |
| 64 | `C6` | [RPCInventoryItemTransferToSlot](Devices-and-Interaction#inventoryitemtransfer) |
| 65 | `C7` | [RPCInventoryItemTransferAll](Client-RPCs#65-inventoryitemtransferall) |
| 66 | `C8` | [RPCInventoryCompact](Client-RPCs#66-inventorycompact) |
| 67 | `C9` | [RPCInventorySort](Client-RPCs#67-inventorysort) |
| 68 | `CA` | [RPCInventoryArrange](Client-RPCs#68-inventoryarrange) |
| 69 | `CB` | [RPCInventoryItemSwap](Devices-and-Interaction#inventoryitemtransfer) |
| 70 | `CC` | [RPCStorageItemSell](Client-RPCs#70-storageitemsell) |
| 71 | `CD` | [RPCStorageItemBuy](Client-RPCs#71-storageitembuy) |
| 72 | `CE` | [RPCTimeSync](Server-RPCs#72-timesync) |
| 73 | `CF` | [RPCServerInfo](Connection#serverinfo-73) |
| 74 | `D0` | [RPCEntityEvent](Server-RPCs#74-entityevent) |
| 75 | `D1` | [RPCAoETriggered](Server-RPCs#75-aoetriggered) |
| 76 | `D2` | [RPCSetInputMovement](Client-RPCs#76-setinputmovement) |
| 77 | `D3` | [RPCEntityPerformedAbility](Client-RPCs#77-entityperformedability) |
| 78 | `D4` | [RPCEntityStartedSequentialCombo](Creature-AI#fields-of-78-to-80) |
| 79 | `D5` | [RPCSetEntityActionState](Creature-AI#fields-of-78-to-80) |
| 80 | `D6` | [RPCEntityActionRecovery](Creature-AI#fields-of-78-to-80) |
| 81 | `D7` | [RPCExecuteEntityAction](Devices-and-Interaction#interacting) |
| 82 | `D8` | [RPCSendBroadcastMessage](Server-RPCs#82-sendbroadcastmessage) |
| 83 | `D9` | [RPCCraftingNotification](Crafting#83-craftingnotification) |
| 84 | `DA` | [RPCCraftedItem](Crafting#84-crafteditem) |
| 85 | `DB` | [RPCGetUserToken](Authentication#rpc-85-getusertoken-server-to-client) |
| 86 | `DC` | [RPCSetUserToken](Authentication#rpc-86-setusertoken-client-to-server) |
| 87 | `DD` | [RPCApplyImpulse](Health-and-Death#knockback-and-stun) |
| 88 | `DE` | [RPCTemperaturePing](Temperature#temperatureping-88) |
| 89 | `DF` | [RPCCoreTemperatureAdjustment](Temperature#coretemperatureadjustment-89) |
| 90 | `E0` | [RPCAllowFriendToEditHomeIsland](Client-RPCs#90-allowfriendtoedithomeisland) |
| 91 | `E1` | [RPCXPGained](Jobs-and-XP#xpgained-91) |
| 92 | `E2` | [RPCInputStateChanged](Client-RPCs#92-inputstatechanged) |
| 93 | `E3` | [RPCMarkChallengeComplete](Jobs-and-XP#markchallengecomplete-93) |
| 94 | `E4` | RPCHandInCQItems |
| 95 | `E5` | [RPCPvPPlayerChangedTeam](Server-RPCs#95-pvpplayerchangedteam) |
| 96 | `E6` | [RPCPvPPlayerRequestJoinTeam](Client-RPCs#96-pvpplayerrequestjointeam) |
| 97 | `E7` | [RPCPvPWaitingInfo](PvP-and-Game-Queues#rpcs-1) |
| 98 | `E8` | [RPCMakeAFriendChallengeEvent](Client-RPCs#98-makeafriendchallengeevent) |
| 99 | `E9` | [RPCMovementConsumesStamina](Client-RPCs#99-movementconsumesstamina) |
| 100 | `EA` | [RPCEndRace](Server-RPCs#100-endrace) |
| 101 | `EB` | RPCPlacedVoxel |
| 102 | `EC` | [RPCCollectDailyReward](Daily-Rewards#rpcs) |
| 103 | `ED` | [RPCDailyRewardSentToMailbox](Mail#103-dailyrewardsenttomailbox) |
| 104 | `EE` | [RPCShopItemsSentToMailbox](Mail#104-shopitemssenttomailbox) |
| 105 | `EF` | [RPCNarrativeCompleted](Client-RPCs#105-narrativecompleted) |
| 106 | `F0` | RPCLocomotionMovementTypeChanged |
| 107 | `F1` | RPCPlayFullScreenVideo |
| 108 | `F2` | RPCFullScreenVideoCompleted |
| 109 | `F3` | RPCMenuOpened |
| 110 | `F4` | RPCMenuClosed |
| 111 | `F5` | RPCActionShowDialog |
| 112 | `F6` | [RPCBlueprintCreationSetName](Blueprints#in-the-studio-client---server) |
| 113 | `F7` | [RPCBlueprintCreationSetPhotoUUIDs](Blueprints#in-the-studio-client---server) |
| 114 | `F8` | [RPCBlueprintCreationSetTags](Blueprints#in-the-studio-client---server) |
| 115 | `F9` | [RPCBlueprintCreationSetAllowGenericProps](Blueprints#in-the-studio-client---server) |
| 116 | `FA` | [RPCBlueprintCreationDestroy](Blueprints#in-the-studio-client---server) |
| 117 | `FB` | [RPCBlueprintCreationSubmit](Blueprints#in-the-studio-client---server) |
| 118 | `FC` | [RPCBlueprintSubmissionNotification](Blueprints#118-submissionnotification) |
| 119 | `FD` | [RPCBlueprintConstructionConsumeDroppedItems](Blueprints#at-the-projector-client---server) |
| 120 | `FE` | [RPCBlueprintConstructionPurchaseRemainingItems](Blueprints#at-the-projector-client---server) |
| 121 | `FF 00` | [RPCBlueprintConstructionCompleteWithHardCurrency](Blueprints#at-the-projector-client---server) |
| 122 | `FF 01` | [RPCBlueprintConstructionComplete](Blueprints#at-the-projector-client---server) |
| 123 | `FF 02` | [RPCBlueprintShopPurchaseStudioScroll](Blueprints#in-the-shop) |
| 124 | `FF 03` | [RPCBlueprintShopPurchaseBlueprint](Blueprints#in-the-shop) |
| 125 | `FF 04` | [RPCBlueprintShopPurchaseFailed](Blueprints#in-the-shop) |
| 126 | `FF 05` | [RPCBlueprintShopRevoke](Blueprints#in-the-shop) |
| 127 | `FF 06` | [RPCBlueprintRevokeResult](Blueprints#in-the-shop) |
| 128 | `FF 07` | [RPCBlueprintRequestSourceData](Blueprints#in-the-shop) |
| 129 | `FF 08` | [RPCBlueprintSourceDataRequested](Blueprints#in-the-shop) |
| 130 | `FF 09` | [RPCBlueprintClaimBlueprintSalesCommission](Blueprints#in-the-shop) |
| 131 | `FF 0A` | [RPCBlueprintSaleClaimResult](Blueprints#in-the-shop) |
| 132 | `FF 0B` | [RPCJoinPvPWorld](PvP-and-Game-Queues#132-joinpvpworld) |
| 133 | `FF 0C` | [RPCJoinHomeWorld](Worlds-and-Travel#client-side-asking-to-travel) |
| 134 | `FF 0D` | [RPCJoinSocialHub](Worlds-and-Travel#client-side-asking-to-travel) |
| 135 | `FF 0E` | [RPCJoinDestinationSelectionWorld](Client-RPCs#135-joindestinationselectionworld) |
| 136 | `FF 0F` | [RPCRequestAdventureStart](Worlds-and-Travel#requestadventurestart-136-ff-0f) |
| 137 | `FF 10` | [RPCRequestWorldTeleport](Worlds-and-Travel#client-side-asking-to-travel) |
| 138 | `FF 11` | [RPCDisableTeleportingAnim](Client-RPCs#requests-the-server-can-ignore) |
| 139 | `FF 12` | [RPCRequestCharacterServerTeleport](Social-Graph#139-requestcharacterserverteleport-ff-12) |
| 140 | `FF 13` | [RPCTransferToServer](Worlds-and-Travel#transfertoserver-and-teleportbegins-payloads) |
| 141 | `FF 14` | RPCDebugSetTeleporterTarget |
| 142 | `FF 15` | [RPCRequestRespawn](Health-and-Death#respawn) |
| 143 | `FF 16` | [RPCNewMailRecieved](Mail#143-newmailrecieved) |
| 144 | `FF 17` | [RPCMailRead](Mail#144-mailread) |
| 145 | `FF 18` | [RPCMailCheck](Mail#145-mailcheck) |
| 146 | `FF 19` | [RPCDeleteMail](Mail#146-deletemail) |
| 147 | `FF 1A` | [RPCTakeMailAttachment](Mail#147-takemailattachment) |
| 148 | `FF 1B` | [RPCRemoteMailSynced](Mail#148-remotemailsynced) |
| 149 | `FF 1C` | [RPCSetMailBoostStatus](Mail#149-setmailbooststatus) |
| 150 | `FF 1D` | [RPCRequestMOTD](Daily-Rewards#rpcs) |
| 151 | `FF 1E` | [RPCMessageOfTheDay](Daily-Rewards#151-messageoftheday) |
| 152 | `FF 1F` | [RPCUpdateDailyInfo](Daily-Rewards#rpcs) |
| 153 | `FF 20` | [RPCEntityAdd](Entity-Sync#entityadd) |
| 154 | `FF 21` | [RPCEntitySync](Entity-Sync#sync-block) |
| 155 | `FF 22` | [RPCEntityMoved](Client-RPCs#155-entitymoved) |
| 156 | `FF 23` | RPCEntityRemoved |
| 157 | `FF 24` | [RPCUnlockPosition](Client-RPCs#requests-the-server-can-ignore) |
| 158 | `FF 25` | RPCSetClientLocalPlayerEntity |
| 159 | `FF 26` | [RPCPlayerSpawned](Health-and-Death#respawn) |
| 160 | `FF 27` | [RPCSetLookAtDirection](Client-RPCs#160-setlookatdirection) |
| 161 | `FF 28` | [RPCSetDefaultFacePose](Client-RPCs#requests-the-server-can-ignore) |
| 162 | `FF 29` | RPCSaveCharacterName |
| 163 | `FF 2A` | RPCCharacterCreationResponse |
| 164 | `FF 2B` | [RPCSetPlayerSigil](Client-RPCs#164-setplayersigil) |
| 165 | `FF 2C` | [RPCStartOpeningMysteryBox](Mystery-Boxes#165-startopeningmysterybox-client--server) |
| 166 | `FF 2D` | [RPCMysteryBoxPrizesDetermined](Mystery-Boxes#166-mysteryboxprizesdetermined-server--client) |
| 167 | `FF 2E` | [RPCCompleteCollectionMysteryBox](Mystery-Boxes#167-completecollectionmysterybox-client--server) |
| 168 | `FF 2F` | [RPCMysteryBoxOpenedNotification](Mystery-Boxes#168-mysteryboxopenednotification-server--client) |
| 169 | `FF 30` | [RPCSealedDoorOpenedNotification](End-Game-Dungeons#doors) |
| 170 | `FF 31` | [RPCTouchedVoxelTrackingSyncUp](Client-RPCs#170-touchedvoxeltrackingsyncup) |
| 171 | `FF 32` | [RPCActivateJobChallenge](Jobs-and-XP#activatejobchallenge-171) |
| 172 | `FF 33` | RPCActivateCommunityQuest |
| 173 | `FF 34` | [RPCQuestContinueChoice](Client-RPCs#requests-the-server-can-ignore) |
| 174 | `FF 35` | RPCEnableGMPower |
| 175 | `FF 36` | RPCDebugRequestAddItemToInventory |
| 176 | `FF 37` | RPCDebugRequestGenerateInventoryItemJSON |
| 177 | `FF 38` | RPCReturnInventoryItemJSON |
| 178 | `FF 39` | RPCDebugEnableMechanic |
| 179 | `FF 3A` | RPCDebugEnablePermission |
| 180 | `FF 3B` | RPCDebugUseLocalInstanceConfigFile |
| 181 | `FF 3C` | RPCDebugRequestAddEntity |
| 182 | `FF 3D` | RPCDebugRequestRespawnPlayer |
| 183 | `FF 3E` | RPCDebugRequestDeleteEntity |
| 184 | `FF 3F` | RPCDebugRequestDeleteEntitiesWithComponent |
| 185 | `FF 40` | RPCDebugRequestAITree |
| 186 | `FF 41` | RPCDebugRequestEntityInfo |
| 187 | `FF 42` | RPCReturnAIInfo |
| 188 | `FF 43` | RPCReturnEntityInfo |
| 189 | `FF 44` | RPCDebugSetJobRank |
| 190 | `FF 45` | RPCDebugAddXP |
| 191 | `FF 46` | RPCDebugSetJobChallengeProgress |
| 192 | `FF 47` | RPCDebugActivateJobChallenge |
| 193 | `FF 48` | RPCDebugResetJobChallenge |
| 194 | `FF 49` | RPCDebugCompleteJobChallenge |
| 195 | `FF 4A` | RPCDebugDeactivateJobChallenge |
| 196 | `FF 4B` | [RPCDebugForceSendTimedAdventureMail](Mail#196-debugforcesendtimedadventuremail) |
| 197 | `FF 4C` | RPCDebugForceRefreshJobChallenges |
| 198 | `FF 4D` | RPCDebugSetSigilRank |
| 199 | `FF 4E` | RPCDebugAddSigilProgress |
| 200 | `FF 4F` | RPCDebugSetEasyBuilding |
| 201 | `FF 50` | RPCDebugLearnRecipe |
| 202 | `FF 51` | RPCDebugForgetRecipe |
| 203 | `FF 52` | RPCDebugStartAdventure |
| 204 | `FF 53` | RPCDebugEndAdventure |
| 205 | `FF 54` | RPCDebugAddQuestToVendor |
| 206 | `FF 55` | RPCDebugRemoveQuestFromVendor |
| 207 | `FF 56` | RPCEnableDebugRendering |
| 208 | `FF 57` | RPCAddDebugPrimitiveAABox |
| 209 | `FF 58` | RPCAddDebugPrimitiveLine |
| 210 | `FF 59` | RPCAddDebugPrimitiveSphere |
| 211 | `FF 5A` | RPCAddDebugPrimitiveCylinder |
| 212 | `FF 5B` | RPCAddDebugPrimitiveCircle |
| 213 | `FF 5C` | RPCAddDebugPrimitiveText |
| 214 | `FF 5D` | RPCAddDebugPrimitiveTriangle |
| 215 | `FF 5E` | RPCAddDebugPrimitiveQuad |
| 216 | `FF 5F` | RPCAddDebugPrimitiveCone |
| 217 | `FF 60` | RPCRemoveDebugPrimitive |
| 218 | `FF 61` | RPCChangeDebugPrimitive |
| 219 | `FF 62` | RPCDebugSetTimeOfDay |
| 220 | `FF 63` | RPCServerStats |
| 221 | `FF 64` | RPCServerProfiles |
| 222 | `FF 65` | RPCRequestServerProfiles |
| 223 | `FF 66` | RPCDebugPopulateLoadout |
| 224 | `FF 67` | RPCDebugEquipmentChanged |
| 225 | `FF 68` | RPCDebugDamageEntity |
| 226 | `FF 69` | RPCDebugAddPlayerPremiumSeconds |
| 227 | `FF 6A` | RPCDebugSetDurabilityHealthFraction |
| 228 | `FF 6B` | RPCDebugAdjustEntityHP |
| 229 | `FF 6C` | RPCDebugUpdateEntityHPRegen |
| 230 | `FF 6D` | RPCDebugSetInteractionEnabled |
| 231 | `FF 6E` | RPCDebugSetArbitrarilySealed |
| 232 | `FF 6F` | RPCDebugCreateInteractionTriggerEntity |
| 233 | `FF 70` | RPCDebugClearAllInteractionTriggerEntities |
| 234 | `FF 71` | [RPCRunMeandrosActions](Block-Properties#runmeandrosactions-234) |
| 235 | `FF 72` | RPCDebugRequestLootBalancerInfo |
| 236 | `FF 73` | RPCDebugReturnLootBalancerInfo |
| 237 | `FF 74` | RPCDebugDumpHeapToCSV |
| 238 | `FF 75` | RPCDebugDumpSyncDataStats |
| 239 | `FF 76` | RPCDebugSetInfiniteSpawnDistance |
| 240 | `FF 77` | RPCDebugRenderAIEntityDetails |
| 241 | `FF 78` | RPCDebugRenderInfoAllAIEntities |
| 242 | `FF 79` | [RPCDebugSetBuildOffState](PvP-and-Game-Queues#voting) |
| 243 | `FF 7A` | RPCDebugSetShortResetProgressDeadlines |
| 244 | `FF 7B` | RPCDebugSetShortExpiryDeadlines |
| 245 | `FF 7C` | RPCDebugCommand |
| 246 | `FF 7D` | RPCDebugFillPowerBar |
| 247 | `FF 7E` | RPCDebugPauseLogicNetwork |
| 248 | `FF 7F` | RPCDebugStepLogicNetwork |
| 249 | `FF 80` | RPCDebugFeatureUnlockingUnlockAll |
| 250 | `FF 81` | RPCDebugFeatureUnlockingResetAll |
| 251 | `FF 82` | RPCDebugFeatureUnlockingSetUpdatesDisabled |
| 252 | `FF 83` | RPCDebugFeatureUnlockingSetIndividualUnlocked |
| 253 | `FF 84` | RPCDebugToggleActiveEvent |
| 254 | `FF 85` | RPCDebugRandomisePromotedShopItems |
| 255 | `FF 86` | RPCForcePhotoCapture |
| 256 | `FF 87` | RPCRefreshPhotoMetadata |
| 257 | `FF 88` | [RPCPlayerHitByAnother](Client-RPCs#257-playerhitbyanother) |
| 258 | `FF 89` | [RPCBuildingGridActivated](Client-RPCs#requests-the-server-can-ignore) |
| 259 | `FF 8A` | [RPCSetBuildOffScores](PvP-and-Game-Queues#voting) |
| 260 | `FF 8B` | [RPCEquipmentMaterialChanged](Client-RPCs#260-equipmentmaterialchanged) |
| 261 | `FF 8C` | [RPCTodoListTaskErase](Jobs-and-XP#todolistsettasktimestamp-264) |
| 262 | `FF 8D` | [RPCTodoListTaskAdd](Jobs-and-XP#todolistsettasktimestamp-264) |
| 263 | `FF 8E` | [RPCTodoListTaskRemove](Jobs-and-XP#todolisttaskremove-263) |
| 264 | `FF 8F` | [RPCTodoListSetTaskTimestamp](Jobs-and-XP#todolistsettasktimestamp-264) |
| 265 | `FF 90` | [RPCNotifyPhotoCaptured](Photos#notifyphotocaptured-265) |
| 266 | `FF 91` | [RPCPhotoDelete](Photos#photodelete-266) |
| 267 | `FF 92` | [RPCPhotoValidated](Photos#photovalidated-267) |
| 268 | `FF 93` | RPCRequestStartAnimationSequence |
| 269 | `FF 94` | RPCAnimationSequenceFadeComplete |
| 270 | `FF 95` | RPCSetAnimationSequenceProgressData |
| 271 | `FF 96` | RPCAnimationSequenceCompleted |
| 272 | `FF 97` | RPCAnimationSequenceStarting |
| 273 | `FF 98` | RPCDebugRequestStartAnimationSequence |
| 274 | `FF 99` | RPCDebugRequestAnimationSequenceNetworkCatchup |
| 275 | `FF 9A` | RPCDebugAnimationSequenceCatchup |
| 276 | `FF 9B` | RPCMoveItemToCraftingDropSlot |
| 277 | `FF 9C` | RPCRemoveItemFromCraftingDropSlot |
| 278 | `FF 9D` | RPCPerformCraftingDropSlotAction |
| 279 | `FF 9E` | [RPCRepairItem](Client-RPCs#279-repairitem) |
| 280 | `FF 9F` | [RPCPlayerDodged](Client-RPCs#280-playerdodged) |
| 281 | `FF A0` | [RPCEntityDodged](Creature-AI#281-entitydodged-ff-a0) |
| 282 | `FF A1` | RPCNarrativeDidNotComplete |
| 283 | `FF A2` | [RPCShopPurchaseWithCurrency](Client-RPCs#283-shoppurchasewithcurrency) |
| 284 | `FF A3` | [RPCShopPurchaseWithInventoryItem](Client-RPCs#284-shoppurchasewithinventoryitem) |
| 285 | `FF A4` | [RPCNPCShopSell](Client-RPCs#285-npcshopsell) |
| 286 | `FF A5` | [RPCProjectileImpacted](Client-RPCs#286-projectileimpacted) |
| 287 | `FF A6` | RPCBatch |
| 288 | `FF A7` | [RPCDeleteNotification](Client-RPCs#requests-the-server-can-ignore) |
| 289 | `FF A8` | RPCDebugAddNotification |
| 290 | `FF A9` | [RPCAiStateAudioEvent](Creature-AI#290-aistateaudioevent-ff-a9) |
| 291 | `FF AA` | [RPCSetIslandPublished](Island-Publishing#291-setislandpublished) |
| 292 | `FF AB` | [RPCAllowHomeIslandToBeEdited](Island-Publishing#292-allowhomeislandtobeedited) |
| 293 | `FF AC` | [RPCExtraHomeIslandCreated](Home-Islands#rpc-293-extrahomeislandcreated-ff-ac) |
| 294 | `FF AD` | [RPCExtraBlueprintStudioCreated](Blueprints#294-extrablueprintstudiocreated) |
| 295 | `FF AE` | [RPCPerformJump](Client-RPCs#295-performjump) |
| 296 | `FF AF` | RPCEntityJumped |
| 297 | `FF B0` | [RPCPlayerAcceptedFriendInvite](Client-RPCs#requests-the-server-can-ignore) |
| 298 | `FF B1` | RPCPlayerUnfriended |
| 299 | `FF B2` | [RPCPlayerKicked](Client-RPCs#300-playerkickconfirmed) |
| 300 | `FF B3` | [RPCPlayerKickConfirmed](Client-RPCs#300-playerkickconfirmed) |
| 301 | `FF B4` | RPCPlayerRankedUp |
| 302 | `FF B5` | [RPCDisplayPlayerJobRankUp](Jobs-and-XP#302-displayplayerjobrankup) |
| 303 | `FF B6` | [RPCAddPerk](Client-RPCs#requests-the-server-can-ignore) |
| 304 | `FF B7` | [RPCRemovePerk](Client-RPCs#requests-the-server-can-ignore) |
| 305 | `FF B8` | [RPCSetFullBodyAnimationData](Mystery-Boxes#305-setfullbodyanimationdata-client--server) |
| 306 | `FF B9` | [RPCInformWorldLiked](Island-Publishing#306-informworldliked) |
| 307 | `FF BA` | [RPCReportPublishWorldError](Island-Publishing#307-reportpublishworlderror) |
| 308 | `FF BB` | [RPCGuildCreate](Guilds#308-guildcreate) |
| 309 | `FF BC` | [RPCGuildIncreaseMemberLimit](Guilds#309-guildincreasememberlimit) |
| 310 | `FF BD` | [RPCGuildLeave](Guilds#310-guildleave) |
| 311 | `FF BE` | [RPCGuildInvite](Guilds#311-guildinvite) |
| 312 | `FF BF` | [RPCGuildRemove](Guilds#312-guildremove) |
| 313 | `FF C0` | [RPCGuildOperationResult](Guilds#313-guildoperationresult) |
| 314 | `FF C1` | [RPCGuildNotification](Guilds#314-guildnotification) |
| 315 | `FF C2` | [RPCGuildInvitationResult](Guilds#315-guildinvitationresult) |
| 316 | `FF C3` | [RPCExtraGuildIslandCreated](Guilds#316-extraguildislandcreated) |
| 317 | `FF C4` | [RPCGroupRequest](Groups#rpcs) |
| 318 | `FF C5` | [RPCGroupRequestReject](Groups#rpcs) |
| 319 | `FF C6` | [RPCGroupRequestAccept](Groups#rpcs) |
| 320 | `FF C7` | [RPCGroupLeave](Groups#rpcs) |
| 321 | `FF C8` | [RPCGroupKickPlayer](Groups#rpcs) |
| 322 | `FF C9` | [RPCGroupJoinLeader](Groups#rpcs) |
| 323 | `FF CA` | [RPCGroupNotification](Groups#323-groupnotification) |
| 324 | `FF CB` | [RPCInstanceOpenForMatchmakingNewPlayersState](PvP-and-Game-Queues#rpcs) |
| 325 | `FF CC` | [RPCGroupOpenInstanceForMatchmakingNewPlayers](Groups#rpcs) |
| 326 | `FF CD` | [RPCGameQueueRequest](PvP-and-Game-Queues#rpcs) |
| 327 | `FF CE` | [RPCGameQueueRespondToInvite](PvP-and-Game-Queues#rpcs) |
| 328 | `FF CF` | [RPCGameQueueInviteFailed](PvP-and-Game-Queues#rpcs) |
| 329 | `FF D0` | RPCDebugNeverQueueForGames |
| 330 | `FF D1` | [RPCAddLogicNetworkConnection](Devices-and-Interaction#add-and-remove-a-wire) |
| 331 | `FF D2` | [RPCRemoveLogicNetworkConnection](Devices-and-Interaction#add-and-remove-a-wire) |
| 332 | `FF D3` | [RPCLogicNetworkDelayTimeUpdate](Devices-and-Interaction#not-supported-by-the-36731-data) |
| 333 | `FF D4` | [RPCSyncLogicNetwork](Devices-and-Interaction#state) |
| 334 | `FF D5` | [RPCLogicNetworkAlphaNumericChange](Devices-and-Interaction#3d-letters) |
| 335 | `FF D6` | [RPCRewardTrackStageBuy](Island-Publishing#335-rewardtrackstagebuy-336-rewardtrackstageclaimcompleted) |
| 336 | `FF D7` | [RPCRewardTrackStageClaimCompleted](Island-Publishing#335-rewardtrackstagebuy-336-rewardtrackstageclaimcompleted) |
| 337 | `FF D8` | [RPCPromotionAddedToIsland](Island-Publishing#337-promotionaddedtoisland) |
| 338 | `FF D9` | [RPCBuyIslandPromotions](Island-Publishing#338-buyislandpromotions) |
| 339 | `FF DA` | RPCJoinBuildCompetition |
| 340 | `FF DB` | [RPCRequestBuildVolume](Volume-Build-Tool#340-requestbuildvolume) |

## Client handlers

`ClientNet_RegisterRpcHandlers` (`FUN_007CF5A0`) registers the handlers for the RPCs the client
receives. Each register function allocates the RPC's reader object and stores it under the
ordinal; the reader's second virtual function decodes the payload and calls the handler. An
ordinal missing here has no handler in 36731: the client ignores it when the server sends it.

| Ordinal | RPC | Handler | Registered by |
|---:|---|---|---|
| 0 | RPCQuitGame | `FUN_007D26E0` | `FUN_007DC910` |
| 1 | RPCSentErrorToClient | `FUN_007D26F0` | `FUN_007DD0F0` |
| 2 | RPCShutdownMessage | `FUN_007D29A0` | `FUN_007DDA90` |
| 7 | RPCClientEntitiesSyncFinished | `FUN_007D12F0` | `FUN_007D9AB0` |
| 8 | RPCMapDefinition | `FUN_007D0B00` | `FUN_007DB870` |
| 11 | RPCSetConnectionTimeout | `FUN_007D0EB0` | `FUN_007DD390` |
| 12 | RPCBeginSync | `FUN_007D0ED0` | `FUN_007D93B0` |
| 13 | RPCChunkSync | `FUN_007D0F00` | `FUN_007D99D0` |
| 14 | RPCPartialChunkEditsSync | `FUN_007D1060` | `FUN_007DBDB0` |
| 24 | RPCSetReportUrl | `FUN_007D4670` | `FUN_007DD710` |
| 25 | RPCSetEndGameList | `FUN_007D41F0` | `FUN_007DD470` |
| 26 | RPCSetMapRotationList | `FUN_007D4250` | `FUN_007DD630` |
| 27 | RPCSetUGCIslandListForFTUE | `FUN_007D4310` | `FUN_007DD8D0` |
| 28 | RPCSetSystemCharacterMap | `FUN_007D43B0` | `FUN_007DD7F0` |
| 32 | RPCUpdateVoxelDamage | `FUN_007D3310` | `FUN_007DDFD0` |
| 33 | RPCRemoveVoxelDamage | `FUN_007D33F0` | `FUN_007DCC90` |
| 35 | RPCTeleportBegins | `FUN_00964BA0` | `FUN_00964C00`, called by each game state's enter (`FUN_009644F0`), not by `FUN_007CF5A0` |
| 36 | RPCKillOccurred | `FUN_007D4D00` | `FUN_007DB6B0` |
| 37 | RPCHitOccurred | `FUN_007D4DC0` | `FUN_007DB4F0` |
| 38 | RPCHealOccurred | `FUN_007D4E50` | `FUN_007DB410` |
| 41 | RPCPlayerJoined | `FUN_007D4ED0` | `FUN_007DC130` |
| 42 | RPCPlayerLeft | `FUN_007D4EE0` | `FUN_007DC3D0` |
| 43 | RPCPlayerJoinedPvP | `FUN_007D4EF0` | `FUN_007DC210` |
| 44 | RPCAlterActivePhaseByFactor | `FUN_007D49A0` | `FUN_007D9030` |
| 48 | RPCCombatResult | `FUN_007D2240` | `FUN_007D9B90` |
| 49 | RPCStopCharge | `FUN_007D2500` | `FUN_007DDB70` |
| 50 | RPCEventEffect | `FUN_007D1970` | `FUN_007DAB50` |
| 56 | RPCCraftingFailed | `FUN_007D2FF0` | `FUN_007D9E30` |
| 57 | RPCDismantleFailed | `FUN_007D3050` | `FUN_007DA0D0` |
| 58 | RPCNewResourceEncountered | `FUN_007D30B0` | `FUN_007DBCD0` |
| 72 | RPCTimeSync | `FUN_007D2B00` | `FUN_007DDE10` |
| 73 | RPCServerInfo | `FUN_007D2B30` | `FUN_007DD1D0` |
| 74 | RPCEntityEvent | `FUN_007D13D0` | `FUN_007DA610` |
| 75 | RPCAoETriggered | `FUN_007D2710` | `FUN_007D91F0` |
| 77 | RPCEntityPerformedAbility | `FUN_007D1430` | `FUN_007DA7D0` |
| 78 | RPCEntityStartedSequentialCombo | `FUN_007D1730` | `FUN_007DA990` |
| 79 | RPCSetEntityActionState | `FUN_007D1610` | `FUN_007DD550` |
| 80 | RPCEntityActionRecovery | `FUN_007D16A0` | `FUN_007DA370` |
| 82 | RPCSendBroadcastMessage | `FUN_007D29D0` | `FUN_007DD010` |
| 83 | RPCCraftingNotification | `FUN_007D2E50` | `FUN_007D9F10` |
| 84 | RPCCraftedItem | `FUN_007D2F80` | `FUN_007D9D50` |
| 85 | RPCGetUserToken | `FUN_007D2D70` | `FUN_007DB090` |
| 87 | RPCApplyImpulse | `FUN_007D17C0` | `FUN_007D92D0` |
| 88 | RPCTemperaturePing | `FUN_007D1DD0` | `FUN_007DDD30` |
| 89 | RPCCoreTemperatureAdjustment | `FUN_007D1E50` | `FUN_007D9C70` |
| 91 | RPCXPGained | `FUN_007D31A0` | `FUN_007DE0B0` |
| 95 | RPCPvPPlayerChangedTeam | `FUN_007D4AE0` | `FUN_007DC830` |
| 100 | RPCEndRace | `FUN_007D34A0` | `FUN_007DA290` |
| 101 | RPCPlacedVoxel | `FUN_007D5780` | `FUN_007DBF70` |
| 103 | RPCDailyRewardSentToMailbox | `FUN_007D3680` | `FUN_007D9FF0` |
| 104 | RPCShopItemsSentToMailbox | `FUN_007D36C0` | `FUN_007DD9B0` |
| 106 | RPCLocomotionMovementTypeChanged | `FUN_007D2670` | `FUN_007DB790` |
| 107 | RPCPlayFullScreenVideo | `FUN_007D5C40` | `FUN_007DC050` |
| 111 | RPCActionShowDialog | `FUN_007D2960` | `FUN_007D8D90` |
| 118 | RPCBlueprintSubmissionNotification | `FUN_007D3710` | `FUN_007D9810` |
| 125 | RPCBlueprintShopPurchaseFailed | `FUN_007D3750` | `FUN_007D9650` |
| 127 | RPCBlueprintRevokeResult | `FUN_007D3950` | `FUN_007D9490` |
| 129 | RPCBlueprintSourceDataRequested | `FUN_007D3B10` | `FUN_007D9730` |
| 131 | RPCBlueprintSaleClaimResult | `FUN_007D3C80` | `FUN_007D9570` |
| 140 | RPCTransferToServer | `FUN_007D2E20` | `FUN_007DDEF0` |
| 143 | RPCNewMailRecieved | `FUN_007D2A40` | `FUN_007DBBF0` |
| 148 | RPCRemoteMailSynced | `FUN_007D2AA0` | `FUN_007DCAD0` |
| 153 | RPCEntityAdd | `FUN_007D4BD0` | `FUN_007DA450` |
| 154 | RPCEntitySync | `FUN_007D4C80` | `FUN_007DAA70` |
| 156 | RPCEntityRemoved | `FUN_007D4CC0` | `FUN_007DA8B0` |
| 158 | RPCSetClientLocalPlayerEntity | `FUN_007D10A0` | `FUN_007DD2B0` |
| 159 | RPCPlayerSpawned | `FUN_007D5200` | `FUN_007DC590` |
| 163 | RPCCharacterCreationResponse | `FUN_007D3140` | `FUN_007D98F0` |
| 166 | [RPCMysteryBoxPrizesDetermined](Mystery-Boxes#166-mysteryboxprizesdetermined-server--client) | `FUN_007D3DF0` | `FUN_007DBA30` |
| 168 | [RPCMysteryBoxOpenedNotification](Mystery-Boxes#168-mysteryboxopenednotification-server--client) | `FUN_007D3EA0` | `FUN_007DB950` |
| 169 | RPCSealedDoorOpenedNotification | `FUN_007D4720` | `FUN_007DCF30` |
| 234 | [RPCRunMeandrosActions](Block-Properties#runmeandrosactions-234) | `FUN_007D2910` | `FUN_007DCE50` |
| 255 | RPCForcePhotoCapture | `FUN_007D4120` | `FUN_007DAED0` |
| 256 | RPCRefreshPhotoMetadata | `FUN_007D4180` | `FUN_007DC9F0` |
| 267 | RPCPhotoValidated | `FUN_007D3100` | `FUN_007DBE90` |
| 272 | RPCAnimationSequenceStarting | `FUN_007D5BD0` | `FUN_007D9110` |
| 281 | RPCEntityDodged | `FUN_007D3230` | `FUN_007DA530` |
| 282 | RPCNarrativeDidNotComplete | `FUN_007D32C0` | `FUN_007DBB10` |
| 286 | RPCProjectileImpacted | `FUN_007D25B0` | `FUN_007DC670` |
| 290 | RPCAiStateAudioEvent | `FUN_007D3440` | `FUN_007D8F50` |
| 293 | RPCExtraHomeIslandCreated | `FUN_007D1F90` | `FUN_007DADF0` |
| 294 | RPCExtraBlueprintStudioCreated | `FUN_007D2050` | `FUN_007DAC30` |
| 296 | RPCEntityJumped | `FUN_007D1EC0` | `FUN_007DA6F0` |
| 299 | RPCPlayerKicked | `FUN_007D3530` | `FUN_007DC2F0` |
| 301 | RPCPlayerRankedUp | `FUN_007D5490` | `FUN_007DC4B0` |
| 302 | RPCDisplayPlayerJobRankUp | `FUN_007D5510` | `FUN_007DA1B0` |
| 307 | RPCReportPublishWorldError | `FUN_007D4B60` | `FUN_007DCD70` |
| 313 | [RPCGuildOperationResult](Guilds#313-guildoperationresult) | `FUN_007D44C0` | `FUN_007DB330` |
| 314 | [RPCGuildNotification](Guilds#314-guildnotification) | `FUN_007D4610` | `FUN_007DB250` |
| 316 | [RPCExtraGuildIslandCreated](Guilds#316-extraguildislandcreated) | `FUN_007D2110` | `FUN_007DAD10` |
| 323 | RPCGroupNotification | `FUN_007D43E0` | `FUN_007DB170` |
| 324 | RPCInstanceOpenForMatchmakingNewPlayersState | `FUN_007D2D50` | `FUN_007DB5D0` |
| 328 | RPCGameQueueInviteFailed | `FUN_007D47B0` | `FUN_007DAFB0` |
| 330 | RPCAddLogicNetworkConnection | `FUN_007D5860` | `FUN_007D8E70` |
| 331 | RPCRemoveLogicNetworkConnection | `FUN_007D5910` | `FUN_007DCBB0` |
| 333 | RPCSyncLogicNetwork | `FUN_007D59C0` | `FUN_007DDC50` |
| 337 | RPCPromotionAddedToIsland | `FUN_007D5A50` | `FUN_007DC750` |
