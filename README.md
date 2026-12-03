import customtkinter

# SERVER
import requests

SERVER = "http://10.135.4.13:5000/"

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

# SegmentedButton
def Traffic_Lights_segmented_button_callback(value):
    print("segmented button clicked:", value)

Traffic_Lights_segemented_button_var = customtkinter.StringVar(value="green")
Traffic_Lights_segemented_button = customtkinter.CTkSegmentedButton(Traffic_frame, values=["green", "yellow", "red"],
                                                     command=Traffic_Lights_segmented_button_callback,
                                                     variable=Traffic_Lights_segemented_button_var)

Traffic_Lights_segemented_button.grid(row=1, column=0, padx=5, pady=5)

#-------------------------------------------------------------------------------------------------------------

# Traffic_slider
def Traffic_slider_event(value):
    print(value)

Traffic_slider = customtkinter.CTkSlider(Traffic_frame, from_=0, to=100, command=Traffic_slider_event)
Traffic_slider.grid(row=2, column=0, padx=5, pady=5)



app.mainloop()
