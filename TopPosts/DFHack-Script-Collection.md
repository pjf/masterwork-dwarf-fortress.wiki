## DFHack Script Collection

Here are a list of additional scripts for DFHack. Please add any you know about to this list:

* **[Probability Syndrome](http://www.bay12forums.com/smf/index.php?topic=134774.0)** - Run AutoSyndrome commands which honour reaction probabilities.

* *Your script goes here!*
<spoiler=Announcement.lua>-- makes custom announcements, for example for important items/events that are created in workshops.
-- needs to be called with autosyndrome, using a boiling rock with synclass:announcement.
-- can also be called with syndrometrigger, for example for a disease system that does not clog up the combat log.

local utils = require 'utils'

local function findCiv(arg)
	local entities = df.global.world.entities.all
	if tonumber(arg) then return arg end
	if arg and not tonumber(arg) then 
		for eid,entity in ipairs(entities) do
			if entity.entity_raw.code == arg then return entity end
		end
	end
end

local args = {...}

if not args then qerror("Needs an argument, for example: announcement golem") end

local EventType = args[1]

if not dfhack.isMapLoaded() then
    qerror('Map is not loaded.')
end

local function eventTypeIsNotValid()
	local eventTypes = 
	{
	"example1",
	"example2",
	}
	for _,v in ipairs(eventTypes) do
		if args[1] == v then return false end
	end
	return true
end	
	
	-- if your argument doesnt match the list above
if eventTypeIsNotValid() then
	qerror('Invalid argument. You need the name of an announcement to call.')
end

-- here comes your text
-- you can do ~60 symbols before a line-break is added. Keep it short for best effect.
-- color accepts all color tokens that are valid in raws.
-- COLOR_CYAN, COLOR_WHITE, COLOR_MAGENTA, COLOR_RED, COLOR_BLACK, COLOR_GREEN, COLOR_YELLOW, COLOR_GREY, COLOR_BLUE
-- Text accepts all ANSI symbols, even things like ©¥¤¢†‡‰, calling tiles from the tileset.
-- If played without TrueTypeFont, this allows to make announcements that show tiles.

local function announcement_example1()
dfhack.gui.showAnnouncement(
    'The text you will see ingame when you call example 1',
    COLOR_BROWN, true
)
end

local function announcement_example2()
dfhack.gui.showAnnouncement(
    'The text you will see ingame when you call example 2',
    COLOR_BROWN, true
)
end

-- for each announcement you need another line here.
if EventType=="example1" then announcement_example1()
	elseif EventType=="example2" then announcement_example2()
end

-- This script has been made possible by code from Siren.lua, ForceEvent.lua (Putnam) and coding by Meph. 
</spoiler> <spoiler=Announcement Readme>This script adds announcememts to the game that you can control. You can call them with autosyndrome or syndrometrigger. 

You need a inorganic to create in a reaction:
[PRODUCT:0:1:BOULDER:NONE:INORGANIC:ANNOUNCEMENT_EXAMPLE1]

[INORGANIC:ANNOUNCEMENT_EXAMPLE1]
[USE_MATERIAL_TEMPLATE:STONE_VAPOR_TEMPLATE]
[STATE_NAME_ADJ:ALL_SOLID:announcement]
[SYNDROME][SYN_CLASS:\AUTO_SYNDROME]
[SYN_CLASS:\COMMAND]
[SYN_CLASS:announcement]
[SYN_CLASS:example1]</spoiler>

---

This top-post is generated automatically!  You can [edit it in markdown format](https://github.com/pjf/masterwork-dwarf-fortress/wiki/DFHack-Script-Collection) if you think it's missing something.  **Be bold** with your edits, they're easy to undo!
