-- Native Roblox UI recreation. Visual mockup only. No gameplay changes or remote code.
-- Install as a LocalScript in StarterPlayerScripts in a Roblox experience you own.
local Players=game:GetService('Players')
local UIS=game:GetService('UserInputService')
local player=Players.LocalPlayer
local pg=player:WaitForChild('PlayerGui')
for _,name in ipairs({'OriginalVisualsHD','OriginalVisualsExact','OriginalVisualsInteractive','OriginalVisuals'}) do
 local old=pg:FindFirstChild(name);if old then old:Destroy() end
end
local function C(hex) return Color3.fromRGB(tonumber(hex:sub(1,2),16),tonumber(hex:sub(3,4),16),tonumber(hex:sub(5,6),16)) end
local function new(class,p,props)
 local obj=Instance.new(class)
 for k,v in pairs(props or {}) do obj[k]=v end
 if obj:IsA('GuiBase2d') then pcall(function() obj.AutoLocalize=false end) end
 obj.Parent=p;return obj
end
local function rect(p,x,y,w,h,color,z)
 return new('Frame',p,{Position=UDim2.fromOffset(x,y),Size=UDim2.fromOffset(w,h),BackgroundColor3=C(color or '131313'),BorderSizePixel=0,ZIndex=z or 2})
end
local function round(p,r) new('UICorner',p,{CornerRadius=UDim.new(0,r)}) end
local function stroke(p,c,t) new('UIStroke',p,{Color=C(c),Thickness=t or 1,ApplyStrokeMode=Enum.ApplyStrokeMode.Border}) end
local function line(p,x,y,w,h,c,z) return rect(p,x,y,w,h,c,z) end
local gui=new('ScreenGui',pg,{Name='OriginalVisualsHD',ResetOnSpawn=false,IgnoreGuiInset=true,DisplayOrder=50,ZIndexBehavior=Enum.ZIndexBehavior.Sibling})
local root=rect(gui,0,0,500,360,'131313',1);root.Name='Window'
local scaling=new('UIScale',root,{Scale=1})
local content=rect(root,0,0,500,360,'131313',2);content.BackgroundTransparency=1
local themes={
 {w=494,h=359,bg='131313',text='b9b9b9',muted='747474',accent='abbce3',font=Enum.Font.Arial,sz=11,tab=1,zoom=1},
 {w=921,h=841,bg='0b0b0b',text='c1c1c1',muted='878787',accent='be96c9',font=Enum.Font.Arial,sz=23,tab=1,zoom=.56},
 {w=1125,h=905,bg='191919',text='a8a8a8',muted='777777',accent='efb9f5',font=Enum.Font.Gotham,sz=17,tab=1,zoom=.52}
}
local states={{},{},{}}
local current=1; local T=themes[1];local state=states[1]
local action=nil;local popup=nil;local connections={};local initialized=false
local function connect(signal,fn) local c=signal:Connect(fn);table.insert(connections,c);return c end
local function text(p,x,y,w,h,s,size,col,align,z)
 return new('TextLabel',p,{Position=UDim2.fromOffset(x,y),Size=UDim2.fromOffset(w,h),BackgroundTransparency=1,AutoLocalize=false,Text=tostring(s),TextSize=size or T.sz,Font=T.font,TextColor3=C(col or T.text),TextXAlignment=align or Enum.TextXAlignment.Left,TextYAlignment=Enum.TextYAlignment.Center,TextTruncate=Enum.TextTruncate.AtEnd,BorderSizePixel=0,ZIndex=z or 3})
end
local function hit(p,x,y,w,h,fn,z)
 local b=new('TextButton',p,{Position=UDim2.fromOffset(x,y),Size=UDim2.fromOffset(w,h),BackgroundTransparency=1,Text='',AutoButtonColor=false,ZIndex=z or 5})
 if fn then b.Activated:Connect(fn) end;return b
end
local function read(k,d) if state[k]==nil then state[k]=d end;return state[k] end
local function check(p,x,y,w,label,key,default,style,bind)
 local size=style=='s' and 10 or (style=='b' and 15 or 15)
 local height=style=='s' and 16 or (style=='b' and 40 or 53)
 local boxX=style=='k' and (x+w-size) or x
 local boxY=y+(height-size)/2
 local square=rect(p,boxX,boxY,size,size,style=='k' and '191919' or '141414',4)
 if style~='b' then round(square,style=='k' and 4 or 1) end
 stroke(square,style=='k' and '4e4e4e' or (style=='b' and '000000' or '343434'),style=='s' and 1 or 1.5)
 local tx=style=='k' and x or x+size+(style=='s' and 7 or 22)
 local lbl=text(p,tx,y,w-(tx-x)-size,height,label,nil,style=='s' and (default and 'c0c0c0' or '929292') or nil)
 if bind then
  if style=='s' then local b=rect(p,x+w-43,y+3,41,12,'161616',3);round(b,3);stroke(b,'353535',1);text(b,0,0,41,12,bind,10,'b7b7b7',Enum.TextXAlignment.Center,4)
  else text(p,x+w-65,y,65,height,bind,22,'c3c3c3',Enum.TextXAlignment.Right) end
 end
 local function paint() local on=read(key,default or false);square.BackgroundColor3=C(on and T.accent or (style=='k' and '191919' or '141414'));if style=='s' then lbl.TextColor3=C(on and 'd0d0d0' or '858585') end end
 paint();hit(p,x,y,w,height,function() state[key]=not read(key,false);paint() end)
end
local function slider(p,x,y,w,label,key,lo,hi,initial,fmt,style)
 local barX,barY,barW,barH,tx,ty,tw,th
 if style=='s' then text(p,x,y,w,13,label,11);barX=x+8;barY=y+17;barW=w-16;barH=3;tx=x;ty=y+22;tw=w;th=15
 elseif style=='b' then text(p,x,y,w,28,label,22);barX=x+4;barY=y+35;barW=w-13;barH=14;tx=x+3;ty=y+45;tw=w;th=25
 else text(p,x,y,w*.55,53,label,17);barX=x+w*.58;barY=y+25;local longValue=#fmt(initial)>4 or #fmt(hi)>4;barW=longValue and w*.19 or w*.29;barH=3;tx=barX+barW+11;ty=y;tw=w-(tx-x)+5;th=53 end
 local track=rect(p,barX,barY,barW,barH,style=='k' and '515151' or '242424',4)
 if style=='b' then stroke(track,'000000',1.5) else round(track,1) end
 local fill=rect(track,0,0,0,barH,T.accent,5);local knob
 if style=='k' then knob=rect(track,0,-5,13,13,T.accent,6);round(knob,7)
 else text(p,barX-(style=='b' and 17 or 9),barY-7,10,15,'-',style=='b' and 19 or 10);text(p,barX+barW+2,barY-7,12,15,'+',style=='b' and 19 or 10) end
 local value=text(p,tx,ty,tw,th,'',style=='s' and 10 or (style=='b' and 21 or 17),'bcbcbc',style=='s' and Enum.TextXAlignment.Right or Enum.TextXAlignment.Left,5)
 value.TextTruncate=Enum.TextTruncate.None
 local function draw() local v=read(key,initial);local n=math.clamp((v-lo)/(hi-lo),0,1);fill.Size=UDim2.new(n,0,1,0);if knob then knob.Position=UDim2.new(n,-6,0,-5) end;value.Text=fmt(v) end
 local function update(px) local n=math.clamp((px-track.AbsolutePosition.X)/math.max(track.AbsoluteSize.X,1),0,1);state[key]=lo+n*(hi-lo);draw() end
 draw();local b=hit(p,barX-5,barY-9,barW+10,barH+18,nil,7)
 b.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then action={kind='slider',input=i,update=update};update(i.Position.X) end end)
end
local function dropdown(p,x,y,w,h,key,options,style)
 local field=rect(p,x,y,w,h,style=='s' and '252525' or '141414',4)
 if style=='s' then round(field,3);stroke(field,'373737',1) elseif style=='b' then stroke(field,'000000',2) else line(field,0,h-1,w,1,T.accent,5) end
 local lbl=text(field,style=='s' and 5 or 12,0,w-27,h,read(key,options[1]),style=='s' and 11 or (style=='b' and 22 or 17),'c3c3c3',nil,5)
 if style~='s' then local a=rect(field,w-29,h/2-1,8,2,'b3b3b3',5);a.Rotation=45;local b=rect(field,w-24,h/2-1,8,2,'b3b3b3',5);b.Rotation=-45 end
 hit(field,0,0,w,h,function()
  if popup then popup:Destroy();popup=nil;return end
  local pos=(field.AbsolutePosition-root.AbsolutePosition)/scaling.Scale
  local rh=h;local ph=rh*#options;local py=pos.Y+h;if py+ph>T.h-4 then py=pos.Y-ph end
  popup=rect(content,pos.X,py,w,ph,'202020',30);stroke(popup,'3b3b3b',1)
  for index,opt in ipairs(options) do local b=rect(popup,0,(index-1)*rh,w,rh,'202020',31);text(b,8,0,w-12,rh,opt,style=='s' and 11 or T.sz,nil,nil,32);hit(b,0,0,w,rh,function() state[key]=opt;lbl.Text=opt;if popup then popup:Destroy();popup=nil end end,33) end
 end,8)
end
local function header(p,x,y,w,label)
 local b=rect(p,x,y,w,17,'1a1a1a',3);line(b,0,1,2,15,T.accent,4);text(b,8,0,w-8,17,label,11,'bcbcbc',nil,4)
end
local function group(p,x,y,w,h,label)
 local b=rect(p,x,y,w,h,'0b0b0b',2);stroke(b,'242424',1.5)
 local titleW=math.max(100,#label*12+16);local t=rect(b,(w-titleW)/2,-13,titleW,26,'0b0b0b',3);text(t,0,0,titleW,26,label,22,'bcbcbc',Enum.TextXAlignment.Center,4);return b
end
local function panel(p,x,y,w,h) local b=rect(p,x,y,w,h,'1b1b1b',3);round(b,16);return b end
local function f0(v) return string.format('%.0f',v) end
local function f2(v) return string.format('%.2f',v) end
local function percent(v) return f0(v)..'%' end
local function ms(v) return f0(v)..'ms' end
local function sec(v) return f2(v)..' sec' end
local function deg(v) return string.format('%.1f°',v) end
local function one(v) return string.format('%.1f',v) end
local render
local function tab(p,x,y,w,h,label,i,style)
 local active=T.tab==i;local lbl=text(p,x,y,w,h,label,style=='s' and 11 or (style=='b' and 22 or 17),active and (style=='k' and 'c6c6c6' or 'dddddd') or T.muted,style=='k' and Enum.TextXAlignment.Left or Enum.TextXAlignment.Center,4)
 if active and style=='s' then line(p,x+6,y+h-3,w-12,1,T.accent,5) elseif active and style=='k' then local a=rect(p,201,y+15,4,22,T.accent,5);round(a,2) end
 hit(p,x,y,w,h,function() T.tab=i;render() end,8)
end
local function strafe(p)
 round(root,7);stroke(root,'343434',1)
 -- Rabbit silhouette sampled from the supplied original, using native pixel geometry.
 local rabbit={{23,9,3,0.125},{27,9,1,0.125},{28,9,1,0.250},{29,9,1,0.375},{30,9,1,0.125},{23,10,1,0.250},{24,10,2,0.625},{26,10,1,0.500},{27,10,1,0.375},{28,10,1,0.625},{29,10,1,0.750},{30,10,1,0.625},{31,10,1,0.125},{23,11,1,0.125},{24,11,1,0.625},{25,11,2,1.000},{27,11,1,0.875},{28,11,1,0.750},{29,11,2,1.000},{31,11,1,0.625},{32,11,1,0.125},{24,12,1,0.500},{25,12,1,0.875},{26,12,5,1.000},{31,12,1,0.875},{32,12,1,0.375},{24,13,1,0.250},{25,13,1,0.625},{26,13,6,1.000},{32,13,1,0.625},{33,13,1,0.125},{25,14,1,0.250},{26,14,1,0.750},{27,14,5,1.000},{32,14,1,0.625},{33,14,1,0.125},{26,15,1,0.250},{27,15,1,0.500},{28,15,1,0.875},{29,15,3,1.000},{32,15,1,0.875},{33,15,1,0.500},{34,15,1,0.125},{27,16,1,0.125},{28,16,1,0.375},{29,16,1,0.750},{30,16,3,1.000},{33,16,1,0.875},{34,16,1,0.625},{35,16,1,0.250},{23,17,5,0.125},{28,17,1,0.250},{29,17,1,0.750},{30,17,5,1.000},{35,17,1,0.750},{36,17,1,0.250},{21,18,1,0.125},{22,18,1,0.375},{23,18,1,0.625},{24,18,4,0.750},{28,18,1,0.875},{29,18,7,1.000},{36,18,1,0.625},{37,18,1,0.125},{20,19,1,0.250},{21,19,1,0.625},{22,19,1,0.875},{23,19,13,1.000},{36,19,1,0.750},{37,19,1,0.250},{19,20,1,0.250},{20,20,1,0.625},{21,20,15,1.000},{36,20,1,0.875},{37,20,1,0.375},{18,21,1,0.125},{19,21,1,0.625},{20,21,14,1.000},{34,21,1,0.875},{35,21,1,0.750},{36,21,1,0.500},{37,21,1,0.125},{18,22,1,0.250},{19,22,1,0.750},{20,22,6,1.000},{26,22,2,0.875},{28,22,5,1.000},{33,22,1,0.750},{34,22,1,0.375},{35,22,1,0.125},{18,23,1,0.250},{19,23,1,0.750},{20,23,12,1.000},{32,23,1,0.625},{33,23,1,0.250},{17,24,1,0.125},{18,24,1,0.625},{19,24,1,0.875},{20,24,6,1.000},{26,24,3,0.875},{29,24,3,1.000},{32,24,1,0.625},{33,24,1,0.125},{17,25,1,0.250},{18,25,1,0.750},{19,25,7,1.000},{26,25,1,0.875},{27,25,1,0.750},{28,25,2,0.625},{30,25,3,0.875},{33,25,1,0.500},{34,25,1,0.125},{18,26,1,0.250},{19,26,1,0.500},{20,26,1,0.625},{21,26,6,0.750},{27,26,1,0.625},{28,26,1,0.375},{29,26,1,0.125},{30,26,1,0.250},{31,26,1,0.500},{32,26,2,0.625},{34,26,1,0.250},{21,27,7,0.125}}
 for _,r in ipairs(rabbit) do local f=rect(p,r[1],r[2],r[3],1,T.accent,4);f.BackgroundTransparency=1-r[4] end
 text(p,43,7,133,22,'strafe.one',12,'abbce3')
 for i,v in ipairs({'aimbot','visual','misc','skins','settings'}) do tab(p,189+(i-1)*59,3,55,28,v,i,'s') end
 if T.tab~=1 then return end
 line(p,236,36,4,289,'393939',3);line(p,237,38,2,284,'454545',4)
 header(p,10,34,223,'main settings');header(p,250,34,232,'targeting');header(p,250,81,232,'triggerbot')
 check(p,18,56,199,'enable aimbot','s1',true,'s','m1');check(p,18,75,199,'prefer baim','s2',true,'s');check(p,18,94,199,'silent','s3',false,'s');check(p,18,113,199,'only visible','s4',true,'s');check(p,18,132,199,'override visible','s5',false,'s','m4');check(p,18,151,199,'aim at chickens','s6',false,'s')
 slider(p,17,171,214,'fov','sf',0,180,180,f2,'s');slider(p,17,210,214,'smoothing','ss',1,20,1,f2,'s')
 header(p,10,252,223,'recoil control');check(p,18,274,199,'enable rcs','sr',false,'s');slider(p,17,296,214,'rcs x','sx',0,1,.5,f2,'s');text(p,17,332,214,17,'rcs y',11,'a0a0a0')
 dropdown(p,257,59,151,16,'sh',{'head, upper body','head','upper body','body'},'s');text(p,410,59,69,16,'hitbox',11,'b5b5b5')
 check(p,257,103,210,'enable triggerbot','st',false,'s','m3');slider(p,256,125,225,'delay (ms)','sd',0,1000,150,f2,'s');slider(p,256,164,225,'hitchance','sc',0,100,60,f2,'s')
end
local function bankroll(p)
 stroke(root,'292929',1);local top=rect(p,1,1,919,45,'101010',2);text(top,0,0,919,45,'bankroll mafia',23,'dddddd',Enum.TextXAlignment.Center,4);line(p,2,46,917,1,'8a6c8f',3);line(p,2,794,917,1,'8a6c8f',3)
 for i,v in ipairs({'aim','visuals','skins','misc','config','lua'}) do tab(p,(i-1)*153.5,797,153,42,v,i,'b');if i>1 then line(p,(i-1)*153.5,807,1,22,'555555',3) end end
 if T.tab~=1 then return end
 local weapon=group(p,20,69,430,160,'weapon group');dropdown(weapon,65,50,276,45,'bw',{'shared','pistols','rifles','snipers','smgs'},'b');check(weapon,24,106,380,'override shared','bo',false,'b')
 local gen=group(p,20,249,430,524,'general');check(gen,24,39,380,'aimbot','ba',false,'b','[M1]');text(gen,62,81,270,30,'hitboxes',22,'dddddd');dropdown(gen,65,119,276,44,'bh',{'head, chest...','head','chest','stomach'},'b');check(gen,24,175,380,'backtrack','bb',false,'b');check(gen,24,215,380,'triggerbot','bt',false,'b','[ALT]');text(gen,62,258,270,30,'hitgroups',22,'dddddd');dropdown(gen,65,294,276,44,'bg',{'head, chest...','head','chest','stomach'},'b');check(gen,24,351,380,'magnet','bm',false,'b');check(gen,24,391,380,'penetration','bp',false,'b','[ALT]')
 local aim=group(p,470,69,430,340,'aimbot params');check(aim,24,38,380,'silent','bs',false,'b');slider(aim,61,83,290,'field of view','bf',0,180,0,deg,'b');slider(aim,61,153,290,'smooth','bsm',0,100,0,percent,'b');check(aim,24,219,380,'recoil control','br',false,'b')
 local trig=group(p,470,430,430,343,'triggerbot params');check(trig,24,39,380,'seed prediction','bseed',false,'b');slider(trig,61,86,290,'delay','bd',0,1000,0,ms,'b');slider(trig,61,156,290,'hitchance','bc',0,100,0,percent,'b')
end
-- Stylized native geometry for the weapon tab icons; no external image asset dependency.
local function weaponIcon(p,x,y,i,col)
 local function r(a,b,w,h,rot) local f=rect(p,x+a,y+b,w,h,col,5);f.Rotation=rot or 0;return f end
 if i==1 then r(5,5,28,5);r(5,8,7,13,18);r(9,9,9,3)
 else local long=(i==3 or i==4 or i==6);r(5,10,28,6);r(33,11,long and 34 or 18,3);r(0,12,12,5,-10);r(17,16,6,9,15);if i~=6 then r(28,15,7,12,-20) end;if i==3 or i==4 then r(17,5,23,3);r(21,8,3,3);r(34,8,3,3) end end
end
local function tune(p,x,y)
 for j=0,2 do rect(p,x,y+j*5,14,1,'828282',5);rect(p,x+3+j*3,y-2+j*5,2,5,'828282',5) end
end
local function kamidere(p)
 round(root,16);text(p,950,0,163,33,'KAMIDERE',16,'616161',Enum.TextXAlignment.Right)
 local right=rect(p,207,33,918,872,'121212',2);round(right,15)
 local names={'Combat','Players','World','Misc','Grief','Skins','ConVars','Scripts','Style','Configs'}
 local function mark(i,y)
  local x=38;local cy=y+26;local c='999999'
  local function r(dx,dy,w,h,rot) local f=rect(p,x+dx,cy+dy,w,h,c,4);f.Rotation=rot or 0;return f end
  local function dot(dx,dy,d) local f=r(dx,dy,d,d);round(f,d/2);return f end
  if i==1 then local f=dot(-9,-9,18);f.BackgroundTransparency=1;stroke(f,c,2);r(-1,-11,2,10);local gap=rect(p,x-3,cy-11,6,5,'191919',5);local l=rect(p,x-1,cy-11,2,10,c,6)
  elseif i==2 then local f=dot(-10,-6,20);f.Size=UDim2.fromOffset(20,12);local q=rect(p,x-6,cy-3,12,6,'191919',5);round(q,4);local a=rect(p,x-2,cy-2,4,4,c,6);round(a,2)
  elseif i==3 then r(-8,1,12,5,-45);r(0,0,10,5,45);r(-9,4,18,2)
  elseif i==4 then for j=0,2 do r(-9,-7+j*6,18,1);r(-5+j*4,-9+j*6,3,5) end
  elseif i==5 then dot(-9,-8,6);dot(2,-8,6);local a=r(-10,0,9,7);round(a,3);local b=r(1,0,9,7);round(b,3)
  elseif i==6 then local a=dot(-9,-9,18);local b=rect(p,x+3,cy+1,7,8,'191919',5);round(b,3);for _,pt in ipairs({{-5,-4},{0,-6},{4,-3},{-6,1}}) do local d=rect(p,x+pt[1],cy+pt[2],3,3,'191919',5);round(d,2) end
  elseif i==7 then r(-4,-7,9,2);r(-1,-6,3,12,20);r(-6,5,9,2)
  elseif i==8 then r(-9,-3,8,2,-45);r(-9,3,8,2,45);r(2,-3,8,2,45);r(2,3,8,2,-45)
  elseif i==9 then r(-8,-8,16,16);local a=rect(p,x-5,cy,6,2,'191919',5);a.Rotation=45;local b=rect(p,x-1,cy-1,10,2,'191919',5);b.Rotation=-48
  else r(-7,-9,14,18);for j=0,2 do rect(p,x-4,cy-3+j*4,8,1,'191919',5) end end
 end
 for i,v in ipairs(names) do local y=60+(i-1)*48.6;mark(i,y);tab(p,69,y,127,53,v,i,'k') end
 local weapon=read('kw',1)
 if T.tab~=1 then
  if T.tab==2 then local a=panel(p,231,99,420,174);check(a,17,8,385,'ESP','preview_esp',false,'k');check(a,17,61,385,'Chams','preview_chams',false,'k')
  elseif T.tab==4 then local a=panel(p,231,99,420,174);check(a,17,8,385,'Bunny hop','preview_bhop',false,'k');check(a,17,61,385,'Auto strafe','preview_strafe',false,'k') end
  return
 end
 for i=1,8 do local x=234+(i-1)*110;local col=weapon==i and 'efc3f1' or '969696';if i==1 then text(p,x,43,100,49,'All',17,col,Enum.TextXAlignment.Center,5) else weaponIcon(p,x+22,54,i-1,col) end;hit(p,x,40,100,55,function() state.kw=i;render() end,8) end
 local aim=panel(p,231,99,420,543);local function ck(q,y,label,key) check(q,17,y,385,label,key,false,'k') end
 local function sl(q,y,label,key,lo,hi,init,fmt) slider(q,17,y,385,label,key,lo,hi,init,fmt,'k') end
 ck(aim,8,'Aimbot','ka');tune(aim,356,27);ck(aim,61,'Friendly fire','kf');ck(aim,114,'Visible only','kv');sl(aim,167,'Wall min damage','kwd',1,100,1,f0);ck(aim,220,'Smoke check','ks');ck(aim,273,'Flash check','kflash');sl(aim,326,'Kill delay','kd',0,2,0,sec);text(aim,17,379,202,53,'Bones',17);dropdown(aim,231,386,171,34,'kb',{'none','head','chest','body'},'k');sl(aim,432,'Fov','kfv',0,180,0,f2);sl(aim,485,'Speed','ksp',0,1,1,function(v) return v>.99 and 'instant' or f2(v) end)
 local silent=panel(p,231,665,420,174);ck(silent,8,'Silent','ksi');sl(silent,61,'Backtrack','kback',0,200,0,function(v) return f0(v)..' ms' end);ck(silent,114,'Extended backtrack','kext');tune(silent,356,133)
 local recoil=panel(p,678,99,420,174);ck(recoil,8,'Recoil control','kr');sl(recoil,61,'X','krx',0,2,2,one);sl(recoil,114,'Y','kry',0,2,2,one)
 local trig=panel(p,678,296,420,595);ck(trig,8,'Triggerbot','kt');tune(trig,356,27);ck(trig,61,'Force aimbot','kforce');ck(trig,114,'Friendly fire','ktf');ck(trig,167,'Visible only','ktv');sl(trig,220,'Min damage','ktmin',0,100,0,f0);sl(trig,273,'Wall min damage','ktwall',0,100,0,f0);ck(trig,326,'Smoke check','kts');ck(trig,379,'Flash check','ktflash');sl(trig,432,'Shoot delay','ktshoot',0,2,0,sec);sl(trig,485,'Kill delay','ktkill',0,2,0,sec);text(trig,17,538,205,53,'Hitboxes',17);dropdown(trig,231,544,171,34,'kth',{'none','head','chest','body'},'k')
end
local function maxZoom() local v=gui.AbsoluteSize;return math.max(.1,math.min((v.X-12)/T.w,(v.Y-12)/T.h)) end
local function clampPos(x,y) local v=gui.AbsoluteSize;local s=scaling.Scale;return math.clamp(x,0,math.max(0,v.X-T.w*s)),math.clamp(y,0,math.max(0,v.Y-T.h*s)) end
local function position(x,y) local a,b=clampPos(x,y);root.Position=UDim2.fromOffset(a,b) end
local function resize(s) T.zoom=math.clamp(s,math.min(.35,maxZoom()),maxZoom());scaling.Scale=T.zoom;position(root.Position.X.Offset,root.Position.Y.Offset) end
render=function()
 if popup then popup:Destroy();popup=nil end;action=nil
 content:ClearAllChildren()
 for _,v in ipairs(root:GetChildren()) do if v~=content and v~=scaling then v:Destroy() end end
 root.Size=UDim2.fromOffset(T.w,T.h);content.Size=root.Size;root.BackgroundColor3=C(T.bg)
 if current==1 then strafe(content) elseif current==2 then bankroll(content) else kamidere(content) end
 local dw=current==1 and 185 or (current==2 and T.w-30 or 200)
 local drag=hit(content,0,0,dw,current==1 and 31 or 33,nil,10)
 drag.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then action={kind='move',input=i,start=i.Position,x=root.Position.X.Offset,y=root.Position.Y.Offset} end end)
 local h= current==1 and 14 or 23
 local grip=hit(content,T.w-h,T.h-h,h,h,nil,40)
 -- Invisible except on hover; avoids permanently adding a new element to the references.
 local marks={}
 for j=1,3 do local a=rect(grip,h-4-j*3,h-4, j*3,1,'7a7a7a',41);a.Rotation=-45;a.BackgroundTransparency=1;table.insert(marks,a) end
 grip.MouseEnter:Connect(function() for _,m in ipairs(marks) do m.BackgroundTransparency=0 end end)
 grip.MouseLeave:Connect(function() for _,m in ipairs(marks) do m.BackgroundTransparency=1 end end)
 grip.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then action={kind='resize',input=i,start=i.Position,zoom=scaling.Scale} end end)
end
local function show(i)
 current=i;T=themes[i];state=states[i];render();resize(T.zoom);local v=gui.AbsoluteSize;position((v.X-T.w*scaling.Scale)/2,(v.Y-T.h*scaling.Scale)/2);root.Visible=true
end
connect(UIS.InputChanged,function(i)
 if not action then return end
 if i.UserInputType~=Enum.UserInputType.MouseMovement and i~=action.input then return end
 if action.kind=='slider' then action.update(i.Position.X);return end
 local d=i.Position-action.start
 if action.kind=='move' then position(action.x+d.X,action.y+d.Y)
 elseif action.kind=='resize' then local change=(d.X*T.w+d.Y*T.h)/(T.w*T.w+T.h*T.h);resize(action.zoom+change) end
end)
connect(UIS.InputEnded,function(i) if action and (i==action.input or i.UserInputType==Enum.UserInputType.MouseButton1) then action=nil end end)
local hud=rect(gui,0,0,1,1,'000000',1);hud.BackgroundTransparency=1;hud.Visible=false
local h1=text(hud,0,0,160,22,'250 (281)',16,'eeeeee',Enum.TextXAlignment.Center,3);h1.AnchorPoint=Vector2.new(.5,.5);h1.Position=UDim2.new(.5,0,.5,0)
local h2=text(hud,0,0,160,22,'W — — — —',15,'eeeeee',Enum.TextXAlignment.Center,3);h2.AnchorPoint=Vector2.new(.5,.5);h2.Position=UDim2.new(.5,0,.5,23)
local h3=text(hud,0,0,80,40,'0\nps',15,'eeeeee',Enum.TextXAlignment.Center,3);h3.AnchorPoint=Vector2.new(.5,.5);h3.Position=UDim2.new(.5,0,.5,80)
hud.Size=UDim2.fromScale(1,1);hud.Position=UDim2.fromScale(0,.2)
connect(UIS.InputBegan,function(i,processed)
 if UIS:GetFocusedTextBox() then return end
 local k=i.KeyCode
 if k==Enum.KeyCode.F1 then show(1) elseif k==Enum.KeyCode.F2 then show(2) elseif k==Enum.KeyCode.F3 or k==Enum.KeyCode.F4 then show(3) elseif k==Enum.KeyCode.Insert then root.Visible=not root.Visible elseif k==Enum.KeyCode.F6 then hud.Visible=not hud.Visible end
end)
connect(gui:GetPropertyChangedSignal('AbsoluteSize'),function() if initialized then resize(T.zoom) end end)
gui.Destroying:Connect(function() for _,c in ipairs(connections) do c:Disconnect() end end)
while gui.AbsoluteSize.X<=12 or gui.AbsoluteSize.Y<=12 do task.wait() end
show(1);initialized=true
