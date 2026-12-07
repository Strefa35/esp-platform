message(STATUS "=========| MODULES | LCD_CTRL |==================================")

#####################################
#### SOURCE_LIST
#####################################
# The component is always registered (main declares it during early expansion), but sources are
# compiled only when the module is enabled. LCD_CTRL_ENABLE depends on ESP32/ESP32-S3, so on other
# targets (e.g. ESP32-S2) the component stays empty instead of hitting the #error in lcd_ctrl.c.
set(SOURCE_LIST
)

if(CONFIG_LCD_CTRL_ENABLE)
  list(APPEND SOURCE_LIST
    lcd_ctrl.c
    lcd_helper.c
    lcd_hw.c
    ili9341v.c
    ns2009.c
    fonts/lv_font_material_icons_22.c
    ui/ui_main_screen.c
    ui/ui_eth_info_dialog.c
    ui/ui_wifi_info_dialog.c
    ui/ui_mqtt_info_dialog.c
    ui/ui_theme_dialog.c
    ui/ui_screensaver.c
  )
endif()

#####################################
#### INCLUDE_LIST
#####################################
set(INCLUDE_LIST
  include ../../include ui
)

#####################################
#### REQUIRE_LIST
#####################################
set(REQUIRE_LIST
  driver
  esp_lcd
  esp_netif
  esp_timer
  lvgl
)

#####################################
#### PRIV_REQUIRE_LIST
#####################################
set(PRIV_REQUIRE_LIST 
 
)

#####################################
#### idf_component_register
#####################################
idf_component_register(
  SRCS ${SOURCE_LIST}
  INCLUDE_DIRS ${INCLUDE_LIST}
  REQUIRES ${REQUIRE_LIST}
  PRIV_REQUIRES ${PRIV_REQUIRE_LIST}
)
