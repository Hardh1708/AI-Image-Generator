# AI-Image-Generator
A modern AI image generator built with HTML, CSS and Java Script, featuring a responsive design, theme toggle, and multiple image generation options using hugging face API
# AI Image Generator

This project is a web-based AI image generator that allows users to create unique images from text descriptions. It is built using **HTML**, **CSS**, and **JavaScript**, and leverages the **Hugging Face API** to handle the image generation. The application offers a clean, modern interface with a light/dark theme toggle and a variety of customization options for generating images.

---

### Features

* **User-friendly Interface**: The design is clean and intuitive, making it easy for anyone to generate images.
* **Light and Dark Themes**: The app includes a theme toggle that allows users to switch between light and dark modes, with preferences saved using `localStorage`.
* **Dynamic Image Generation**: Users can input a text prompt and generate images based on the description.
* **Multiple Generation Options**: You can specify the number of images to generate (1 to 4) and choose from different aspect ratios (1:1, 16:9, and 9:16).
* **Hugging Face API Integration**: The application connects to Hugging Face's inference API, supporting several models like Stable Diffusion and FLUX.
* **Responsive Design**: The layout is fully responsive, ensuring a great user experience on both desktop and mobile devices.
* **Download Functionality**: Once an image is generated, a download button appears, allowing you to save the image to your device.
* **Random Prompt Suggestions**: A "dice" button provides a random text prompt to help users get started.

---

### How to Use

1.  **Enter a Prompt**: In the text area, describe the image you want to create.
2.  **Select Options**: Choose your desired AI model, the number of images, and the aspect ratio from the dropdown menus.
3.  **Generate**: Click the **Generate** button to start the process. The images will appear in the gallery grid as they are created.
4.  **Download**: Hover over a generated image to reveal the download button and save it.
