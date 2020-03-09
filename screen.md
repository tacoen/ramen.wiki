
### ambient


File: asset/ambient/ambient/ambient.rpy

 * ramen_ambient(what=None)

### asv-bucket


File: asset/asv/asv/asv-bucket.rpy

 * rai_bucket_param()
 * rai_bucket_worldtime()
 * rai_event_param(obj_id, var=None)

### asv-npc


File: asset/asv/asv/asv-npc.rpy

 * rai_profile(obj_id, var=None)
 * rai_asset_npc(obj_id, var=None)
 * rai_testpose(img)

### asv-ramen


File: asset/asv/asv/asv-ramen.rpy

 * rai_ramen_ico()
 * rai_ramen_vars()
 * rai_ramen_gui()

### asv-scene


File: asset/asv/asv/asv-scene.rpy

 * rai_asset_scene(obj_id, var=None)
 * rai_scenetest(obj_id, tag)

### asv


File: asset/asv/asv/asv.rpy

 * ramen_ai_menu()
 * rai_viewertab(tab)
 * rai_routecontent(tab, obj_id, view, var)
 * rai_param(obj_id, var=None)
 * rai_menu(tab)
 * rai_asset_npc(obj_id, var=None)
 * rai_testpose(img)
 * rai_ctlheader(title=None)

### atm


File: asset/atm/atm/atm.rpy

 * atm(dscr=None)
 * atm_pin(text)
 * atm_balance()
 * atm_payment()
 * atm_withdrawn()
 * atm_mainmenu()

### hud-define


File: asset/hud/hud/hud-define.rpy

 * hc_debug(msg)
 * hc_hbar_pos(obj, topic, val, sty, tcolor="#fff", legend=True, xy=(24,config.screen_height-200))
 * hc_hbar(obj, topic, val, sty, tcolor="#000", legend=True)
 * hc_tbar(element,title='')

### hud


File: asset/hud/hud/hud.rpy

 * hud_toolbar()
 * hud_status()
 * hud_init()
 * hud_stats()
 * hud_inventory()
 * hbox_item(what,value)
 * hc_item(item)
 * hud_legend()

### taskme


File: asset/sphone/apps/1-task/1-task/taskme.rpy

 * phone_app_task(data=False)

### money


File: asset/sphone/apps/3-money/3-money/money.rpy

 * phone_app_money(data=False)

### relationme


File: asset/sphone/apps/5-relation/5-relation/relationme.rpy

 * smp_app_relationme()
 * smp_app_relationme_glance(who)
 * smp_app_relationme_details(who)

### phone


File: asset/sphone/apps/7-phone/7-phone/phone.rpy

 * smp_app_phone()

### phone-call


File: asset/sphone/sphone/phone-call.rpy

 * phone_incoming_notice(who)

### phone


File: asset/sphone/sphone/phone.rpy

 * smp_backbutton(bucket, title='')
 * smp_ui(apps=None)
 * smp_main(apps=None)
 * smp_item(a)

### tv


File: asset/asset/tv.rpy

 * tvshow(list,s=3,loop=True)
 * tv(obj,what,channel=None,length=None,second=3,loop=True)

### c_puzzle


File: minigames/c_puzzle/c_puzzle/c_puzzle.rpy

 * cable_puzzle(rp)
 * rowpuzzle(vars='co')

### 010-commons


<<<<<<< HEAD
=======
File: ramen/ramen/010-commons.rpy

>>>>>>> 479ecf2e0aca87e6d76a369d1444fceaf79de5a0
 * ramen_woclock()
 * ramen_vsdisplay(img, sec=1, bounce=False)
 * scene_mapping(obj, scene_id, img=None, overlays=None, shortcut_position=None,ambient=None)
 * scene_shortcut(scene_id, shorts, position=None)
 * _iblays(obj_id, vars, ontop)
 * _overlays(obj_id, vars, ontop=False)
 * ingame_notify(msg='', icoram=None, who=None)

### 200-inventory-shop


File: ramen/ramen/200-inventory-shop.rpy

 * shop_ui(obj)
 * shop_item(obj, item, width=180)

### screens


File: theme/theme/screens.rpy

 * say(who, what)
 * input(prompt)
 * choice(items)
 * quick_menu()
 * real_quick_menu()
 * navigation()
 * main_menu()
 * game_menu(title, scroll=None, yinitial=0.0)
 * about()
 * save()
 * load()
 * file_slots(title)
 * preferences()
 * history()
 * help()
 * keyboard_help()
 * mouse_help()
 * gamepad_help()
 * confirm(message, yes_action, no_action)
 * skip_indicator()
 * notify(message)
 * nvl(dialogue, items=None)
 * nvl_dialogue(dialogue)
 * quick_menu()


---



[[Home]] | [[Class Index|index]] | [[Function|function]]
