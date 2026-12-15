import customtkinter

# SERVER
import requests

SERVER = "http://10.135.3.160:5550/"

#------------------------------------------------------------

# winddow
customtkinter.set_appearance_mode("dark")
customtkinter.set_default_color_theme("green")

app = customtkinter.CTk()
app.title("Traffic Lights")
app.geometry("400x300")

#-----------------------------------------------

# inside winddow title
title_label = customtkinter.CTkLabel(app, text="Traffic Lights controls", font=("arial", 20, "bold"))
title_label.grid(padx=20, pady=20)

#--------------------------------------------------------------------------------------------------------

# frame
Traffic_frame = customtkinter.CTkFrame(app)
Traffic_frame.grid(padx=20, pady=20)
#---------------------------------------------------

#optionmenu

def bridge_optionmenu_callback(choice):
    print("optionmenu dropdown clicked:", choice)

bridge_optionmenu_var = customtkinter.StringVar(value="bridge status")
bridge_optionmenu = customtkinter.CTkOptionMenu(Traffic_frame,values=["up", "down", "yellow"],
                                         command=bridge_optionmenu_callback,
                                         variable=bridge_optionmenu_var)
bridge_optionmenu.grid(row=1, column=1, padx=20, pady=20)


#------------------------------------------------------------------------
#button

def button_event():
    if bridge_optionmenu_var.get() == "down":
        print("green light is on")

    elif bridge_optionmenu_var.get() == "up":
        print("red light is on")

    else:
        print("yellow light is on")

Traffic_button = customtkinter.CTkButton(Traffic_frame, text="Update", command=button_event)
Traffic_button.grid(row=2, column=1, padx=20, pady=20)

#----------------------------------------------------------------------------------------------------------------
#switch
def switch_event():
    print("switch toggled, current value:", Traffic_Light_switch_var.get())

Traffic_Light_switch_var = customtkinter.StringVar(value="on")
Traffic_Light_switch = customtkinter.CTkSwitch(Traffic_frame, text="off/on:Traffic Lights", command=switch_event,
                                 variable=Traffic_Light_switch_var, onvalue="on", offvalue="off")

Traffic_Light_switch.grid(row=1, column=1, padx=20, pady=20)

#-------------------------------------------------------------------------------------------------------------------

Bridge_is_up = False
Bridge_is_down = True

if True == Bridge_is_down.get():
    payload = {"message":"green Light is on"}
    requests.post(SERVER, data=payload)
    print("sent: green Light is on")

elif True == Bridge_is_up.get():
    payload = {"message":"red light in on"}
    requests.post(SERVER, data=payload)
    print("sent: red light in on")

else:
    payload = {"message":"yellow light is on"}
    requests.post(SERVER, data=payload)
    print("sent: yellow light is on")

#-------------------------------------------------------------------------------------------------------------------

#Traffic Light Control
if Traffic_Light_switch_var.get() == "on":
    payload = {"message": "Traffic Lights are ON"}
    
    requests.post(SERVER, data=payload)
    print("Sent: Traffic Lights are ON")

elif Traffic_Light_switch_var.get() == "off":
    payload = { "message": "Traffic Lights are OFF"}

    requests.post(SERVER, data=payload)
    print("Sent: Traffic Lights are OFF")
else:
    payload = {"message": "Traffic Lights are out of order"}
    requests.post(SERVER, data=payload)
    
app.mainloop()
