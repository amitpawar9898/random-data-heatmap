Random Heatmap Generator

This Python project generates a 10x10 heatmap of random integers using NumPy, Seaborn, and Matplotlib. It provides a simple visualization of numerical data in a colorful and easy-to-read heatmap format.

Features

Generates a 10x10 grid of random integers between 1 and 99.

Creates a heatmap visualization of the data using Seaborn.

Optional annotations to display the actual values on the heatmap.

Customizable color maps for better visual appeal.

Installation

Clone the repository:

git clone https://github.com/your-username/random-heatmap.git
cd random-heatmap


Install the required Python packages:

pip install numpy matplotlib seaborn

Usage

Run the Python script:

python heatmap_generator.py


This will:

Generate a random 10x10 array of integers.

Display the array in the console.

Plot the heatmap using Seaborn and Matplotlib.Customization

Change the grid size by modifying size=(10,10) in the NumPy randint() function.

Change the range of random numbers using low and high parameters.

Change the color map using the cmap parameter in sns.heatmap().
