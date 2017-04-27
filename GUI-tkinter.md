`# -*- coding: utf-8 -*-`
`from Tkinter import *`
`event_title = "event title" # wird zu begin gesetzt`

`image_title # wird global gesetzt`
`image_action = "gelöscht"`

`# monitoraufloesung: w, h`

`# titleframe aufloesung`
`w_tf = w`
`h_tf = h / 10`

`# subframe aufloesung`
`w_sf = w`
`h_sf = 9 * h / 10`

`# padx pady`
`padx_f = w / 100`
`pady_f = h / 200`

`padx_l = padx_f / 2`
`pady_l = pady_f / 2`


`# colors`
`white = "#FFF"`
`red1 = "#F00"`
`red2 = "#900"`





`root = Tk() # Fenster erstellen`
`root.wm_title("Raspberry Pi GUI") # Fenster Titel`
`root.config(background = "#FFFFFF") # Hintergrundfarbe des Fensters`


 
`# Hier kommen die Elemente hin`

`titleFrame = Frame(root, width= w_tf, height = h_tf) # Frame initialisieren`
`titleFrame.grid(row=0, column=0, padx= padx_f, pady= pady_y) # Relative Position und Seitenabstand (padding) angeben`

`# Hier kommen die Elemente des title Frames rein`

`titleLabel = Label(titleFrame, text= event_title)`
`titleLabel.config(foreground = white, background = red1)`
`titleLabel.grid(row=0, column=0, padx= padx_l, pady= pady_l)`


 
`subFrame = Frame(root, width= w_sf, height = w_sf)`
`subFrame.grid(row=1, column=0, padx= padx_f, pady= pady_y)`

`# Hier kommen die Elemente des sub Frames rein`

`subLabel = Label(subFrame, text= "Ihr persönliches Erinnerungsfoto")`
`subLabel.config(foreground = white, background = red2)`
`subLabel.grid(row=0, column=0, padx= padx_l, pady= pady_l)`

`picFrame = Frame(subFrame, width= w_sf, height = w_sf)`
`picFrame.grid(row=1, column=0, padx= padx_f, pady= pady_y)`

`# Hier kommen die Elemente des sub Frames rein`

`picLabel = Label(picFrame, text= "Wählen Sie aus")`
`picLabel.config(foreground = white, background = red2)`
`picLabel.grid(row=0, column=0, padx= padx_l, pady= pady_l)`

`imageEx = PhotoImage(file = image_title)`
`Label(picFrame, image=imageEx).grid(row=0, column=1, padx= padx_l, pady= pady_l)`


`#lowest row stack`

`actionLabel = Label(subFrame, text= "Ihr Foto wird" + image_action)`
`actionLabel.config(foreground = white, background = red2)`
`actionLabel.grid(row=2, column=0, padx= padx_l, pady= pady_l)`

`mail = Entry(subFrame, width=50)`
`mail.grid(row=2, column=0, padx= padx_l, pady= pady_l)`

`idleFrame = Frame(subFrame, width= w_sf, height = w_sf)`
`idleFrame.grid(row=2, column=0, padx= padx_f, pady= pady_y)`

 
`root.mainloop() # GUI wird upgedated. Danach keine Elemente setzen`





`#eingabe mit mail.get() abfragen`
`#mail.tkraise()`

https://infohost.nmt.edu/tcc/help/pubs/tkinter/web/index.html
http://stackoverflow.com/questions/7546050/switch-between-two-frames-in-tkinter/7557028#7557028
http://stackoverflow.com/questions/7546050/switch-between-two-frames-in-tkinter