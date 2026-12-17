import customtkinter
import time

# SERVER
import requests

SERVER = "http://10.135.3.160:5550/post"

#------------------------------------------------------------

# window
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
bridge_optionmenu = customtkinter.CTkOptionMenu(Traffic_frame,values=["up", "down"],
                                         command=bridge_optionmenu_callback,
                                         variable=bridge_optionmenu_var)
bridge_optionmenu.grid(row=1, column=1, padx=20, pady=20)


def master_post_function():

    if Traffic_Light_switch_var.get() == "off":
        print("Traffic Lights are OFF, cannot update lights")

    elif Traffic_Light_switch_var.get() == "on":    # lights
        if bridge_optionmenu_var.get() == "down":
            time.sleep(1)  # Simulate some processing time
            payload = {"message": "lights are red"}
            requests.post(SERVER, data=payload)

            time.sleep(3)  # Simulate some processing time
            payload = {"message": "lights are green"}
            requests.post(SERVER, data=payload)


        elif bridge_optionmenu_var.get() == "up":
            time.sleep(1)  # Simulate some processing time
            payload = {"message": "lights are yellow"}
            requests.post(SERVER, data=payload)

            time.sleep(5)  # Simulate some processing time
            payload = {"message": "lights are red"}
            requests.post(SERVER, data=payload)

            time.sleep(5)  # Simulate some processing time
            payload = {"message": "red lights are blinking"}
            requests.post(SERVER, data=payload)

        else:
            payload = {"message": "lights are out of order"}
            requests.post(SERVER, data=payload)
        

#-------------------------------------------------------------------------------------

# update button

def update_button_event():
    master_post_function()

update_button = customtkinter.CTkButton(Traffic_frame, text="Update Lights", command=update_button_event)

update_button.grid(row=2, column=1, padx=20, pady=20)


#------------------------------------------------------------------------

# switch
def switch_event():
    print("switch toggled, current value:", Traffic_Light_switch_var.get())
    payload = {"message": f"Traffic Lights are {Traffic_Light_switch_var.get().upper()}"}
    requests.post(SERVER, data=payload)

Traffic_Light_switch_var = customtkinter.StringVar(value="off")
Traffic_Light_switch = customtkinter.CTkSwitch(Traffic_frame, text="off/on: Traffic Lights", command=switch_event,
                                 variable=Traffic_Light_switch_var, onvalue="on", offvalue="off")

Traffic_Light_switch.grid(row=3, column=1, padx=20, pady=20)


if Traffic_Light_switch_var.get() == "on":
    payload = {"message": "Traffic Lights are ON"}
    requests.post(SERVER, data=payload)

elif Traffic_Light_switch_var.get() == "off":
    payload = {"message": "Traffic Lights are OFF"}
    requests.post(SERVER, data=payload)

else:
    payload = {"message": "Traffic Lights are out of order"}
    requests.post(SERVER, data=payload)



app.mainloop()
