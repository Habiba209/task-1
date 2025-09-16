import tkinter as tk
from tkinter import messagebox

# Caesar Cipher Logic
def caesar_cipher(text, shift, mode):
    result = ""
    for char in text:
        if char.isalpha():
            base = ord('A') if char.isupper() else ord('a')
            if mode == "encrypt":
                result += chr((ord(char) - base + shift) % 26 + base)
            elif mode == "decrypt":
                result += chr((ord(char) - base - shift) % 26 + base)
        else:
            result += char
    return result

# Event Handler for Button Click
def process_text():
    text = entry_message.get("1.0", tk.END).strip()
    try:
        shift = int(entry_shift.get())
    except ValueError:
        messagebox.showerror("Invalid Input", "Shift value must be an integer.")
        return

    mode = mode_var.get()
    result = caesar_cipher(text, shift, mode)
    output_text.delete("1.0", tk.END)
    output_text.insert(tk.END, result)

# GUI Setup
window = tk.Tk()
window.title("Caesar Cipher GUI")
window.geometry("500x400")
window.resizable(False, False)

# Message Input
tk.Label(window, text="Enter your message:").pack(pady=(10, 0))
entry_message = tk.Text(window, height=5, width=60)
entry_message.pack(pady=(0, 10))

# Shift Input
tk.Label(window, text="Enter shift value:").pack()
entry_shift = tk.Entry(window)
entry_shift.pack(pady=(0, 10))

# Mode Selection
mode_var = tk.StringVar(value="encrypt")
frame_mode = tk.Frame(window)
tk.Radiobutton(frame_mode, text="Encrypt", variable=mode_var, value="encrypt").pack(side=tk.LEFT, padx=10)
tk.Radiobutton(frame_mode, text="Decrypt", variable=mode_var, value="decrypt").pack(side=tk.LEFT, padx=10)
frame_mode.pack(pady=10)

# Process Button
tk.Button(window, text="Process", command=process_text, width=20, bg="lightblue").pack(pady=10)

# Output Box
tk.Label(window, text="Result:").pack()
output_text = tk.Text(window, height=5, width=60, bg="#f0f0f0")
output_text.pack(pady=(0, 20))

# Run the App
window.mainloop()
