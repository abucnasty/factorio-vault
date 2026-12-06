---
draft: true
---
# Background

## Unmitigated pollution is bad for UPS

A megabase on Nauvis produces huge amounts of pollution. The resulting pollution cloud, if remaining unmitigated, would result in severe UPS issues.

https://www.youtube.com/watch?v=FeqeIFdkc8I

There are various ways to mitigate pollution (please refer to abucnastys video regarding the situation in 2.0):

https://www.youtube.com/watch?v=OB-Sbfi9kIs

With 2.1, you can no longer block spawns of biters. Biter domes are theoretically still possible in 2.1 if you accept biters spawning while the nest is recaptured. However, this has not been tested yet. The current main method to reduce pollution on Nauvis is using tree farms.

## How do tree farms work?

The main way pollution is absorb by trees is due to the trees dieing, i.e. going through the stages of ever losing leaves or getting greyer. The mechanic is described in the [Factorio Wiki](https://wiki.factorio.com/pollution#Trees). The passive absorption by (living) trees is basically irrelevant in comparison.

This is where Agriculture towers come into play: New trees are planted, they die and absorb pollution and are replaced after 10 minutes automatically by new trees. Please note that for pollution absorption by dieing, the growth of the tree doesn't matter - a newly planted tree with 0% growth absorbs as much pollution as a fully grown tree.

Spiral pattern

Blueprint examples (Z1K)

Script

```
/c local E=defines.events.on_tower_planted_seed local S=storage if script.get_event_handler(E)and not(S.agri_spirals or S.agri_spiral)then game.print("Planting event already in use.")return end local J={}for id,s in pairs(S.agri_spirals and S.agri_spirals.jobs or{})do if s.tower.valid and s.ordering=="signal-1-outward-v1"then J[id]=s end end local function rank(e)local a,n={},0 for _,section in pairs(e.get_control_behavior().sections)do for _,f in pairs(section.filters)do local v=f.value local c=v and v.type=="virtual"and v.name:match("^signal%-(%w)$")if c and not a[c]then a[c],n=true,n+1 end end end if n==1 then return("123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"):find(next(a),1,true)end if n==2 and a["2"]then a["2"]=nil local k=("ABCDEFGHIJKL"):find(next(a),1,true)return k and k+35 end end local count=0 for _,surface in pairs(game.surfaces)do for _,t in pairs(surface.find_entities_filtered{type="agricultural-tower"})do local id,p=t.unit_number,t.position if not J[id]then local q,n={},0 for _,e in pairs(surface.find_entities_filtered{name="constant-combinator",force=t.force,area={{p.x-9.1,p.y-9.1},{p.x+9.1,p.y+9.1}}})do local x,y=(e.position.x-p.x)/3,(e.position.y-p.y)/3 if math.abs(x-math.floor(x+0.5))<0.01 and math.abs(y-math.floor(y+0.5))<0.01 then local k=rank(e)if not k or q[k]then q=nil;break end q[k],n={entity=e,position=e.position},n+1 end end if q and n==47 then J[id]={tower=t,queue=q,index=1,ordering="signal-1-outward-v1"}end end if J[id]then count=count+1 end end end S.agri_spiral=nil S.agri_spirals={jobs=J}local function done()for id,s in pairs(J)do if not s.tower.valid then J[id]=nil end end if not next(J)then S.agri_spirals=nil script.on_event(E,nil)game.print("Spirals complete; no active copies.")end end local function near(a,b)return math.abs(a.x-b.x)<=1 and math.abs(a.y-b.y)<=1 end local function advance(s)local t=s.tower local plants=t.owned_plants while s.queue[s.index]do local b,planted=s.queue[s.index],false for _,p in pairs(plants)do if p.valid and near(p.position,b.position)then planted=true;break end end if not planted then local inv=t.get_inventory(defines.inventory.agricultural_tower_input)inv.insert{name="tree-seed",count=1}if inv.get_item_count("tree-seed")==0 then game.print("No seed space at tower "..t.unit_number);return end if b.entity.valid and not b.entity.destroy()then game.print("Blocked tower "..t.unit_number)end return end s.index=s.index+1 end J[t.unit_number]=nil end script.on_event(E,function(e)local s=J[e.tower.unit_number]if s and e.plant and e.plant.valid and near(e.plant.position,s.queue[s.index].position)then s.index=s.index+1 advance(s)done()end end)game.print(count.." tower spirals.")for _,s in pairs(J)do advance(s)end done()
```

Text on how to use it
