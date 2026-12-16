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


#------------------------------------------------------------------------

#switch
def switch_event():
    print("switch toggled, current value:", Traffic_Light_switch_var.get())
    payload = {"message": f"Traffic Lights are {Traffic_Light_switch_var.get().upper()}"}
    requests.post(SERVER, data=payload)

    # THIS IS WHERE EVERYTHING HAPPENS WHEN YOU PRESS THE SWITCH, YOU CAN ADD YOUR LOGIC HERE TO CONTROL THE TRAFFIC LIGHTS BASED ON THE SWITCH STATE

Traffic_Light_switch_var = customtkinter.StringVar(value="green")
Traffic_Light_switch = customtkinter.CTkSwitch(Traffic_frame, text="red/green: Traffic Lights", command=switch_event,
                                 variable=Traffic_Light_switch_var, onvalue="green", offvalue="red")

Traffic_Light_switch.grid(row=2, column=1, padx=20, pady=20)



#Traffic Light Control
if Traffic_Light_switch_var.get() == "green":
    payload = {"message": "Traffic Lights are green", 
               "bridge_status": bridge_optionmenu_var.get(), 
               "traffic_light_status": Traffic_Light_switch_var.get()
               }
    requests.post(SERVER, data=payload)

    time.sleep(1)  # Simulate some processing time
    payload = {"bridge_status": bridge_optionmenu_var.get()}
    
    requests.post(SERVER, data=payload)
    time.sleep(1)  # Simulate some processing time
    print("Sent: Traffic Lights are green")


elif Traffic_Light_switch_var.get() == "red":
    payload = { "message": "Traffic Lights are red", 
                   "bridge_status": bridge_optionmenu_var.get(), 
                   "traffic_light_status": Traffic_Light_switch_var.get()
                   }

    time.sleep(1)  # Simulate some processing time
    payload = {"bridge_status": bridge_optionmenu_var.get()}

    requests.post(SERVER, data=payload)
    time.sleep(1)  # Simulate some processing time
    print("Sent: Traffic Lights are yellow")

    requests.post(SERVER, data=payload)
    time.sleep(1)  # Simulate some processing time
    print("Sent: Traffic Lights are red")

else:
    payload = {"message": "Traffic Lights are out of order"}
    requests.post(SERVER, data=payload)
    
app.mainloop()
