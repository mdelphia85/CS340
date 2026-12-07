# CS 340 – Client/Server Development

**Matthew Delphia**  
Southern New Hampshire University  
Computer Science

## Project Overview

The final project involved developing an interactive dashboard for Grazioso Salvare, an organization that identifies and trains dogs for search-and-rescue operations. The dashboard connects to a MongoDB database of animal shelter records and allows users to filter potential rescue dogs based on specific training requirements. It includes an interactive data table, rescue-type filters, a pie chart, and a geographic map that updates when an animal is selected.

## How do you write programs that are maintainable, readable, and adaptable?

I write maintainable software by separating functionality into reusable modules, using descriptive names, documenting the code, and maintaining a consistent structure. During Project One, I developed a Python CRUD module that handled communication with MongoDB. I reused this module in Project Two to connect the dashboard widgets to the database without duplicating connection and query logic.

This approach separates database operations from the user interface, reduces code duplication, simplifies troubleshooting, and makes future modifications easier. The CRUD module could be adapted for inventory management, manufacturing operations, customer management, equipment maintenance, and other MongoDB-backed applications.

## How do you approach a problem as a computer scientist?

I begin by identifying the client's requirements and breaking them into manageable tasks. For Grazioso Salvare, this involved understanding the rescue-dog selection criteria, developing database queries, creating reusable database operations, and connecting those operations to an interactive dashboard. I tested the filters, charts, map, and reset behavior to verify that the application responded to user input.

Unlike previous assignments focused primarily on individual programming concepts, this project required integrating database management, application logic, data visualization, and user interface development into one functioning system.

For future client projects, I would use requirements analysis, modular development, database schema design, appropriate indexing, query optimization, access controls, and incremental testing. These strategies would help ensure that the resulting application satisfies both technical and business requirements.

## What do computer scientists do, and why does it matter?

Computer scientists develop technological solutions that help organizations solve problems, automate processes, improve efficiency, and make informed decisions.

The Grazioso Salvare dashboard demonstrates how software can transform thousands of animal shelter records into meaningful and actionable information. Instead of manually searching records, employees can use the dashboard to identify potential rescue dogs based on specific criteria. This reduces manual effort, improves consistency, and allows the organization to focus more resources on its search-and-rescue mission.

These principles also apply to industrial automation, manufacturing, enterprise resource planning, and other business environments where accurate information and efficient decision-making are essential.

## Portfolio Artifacts

The Project Two artifacts consist of:

- `ProjectTwoDashboard.ipynb` — interactive Grazioso Salvare dashboard.
- `CRUD_Python_Module.py` — reusable MongoDB interface supporting create, read, update, and delete operations.
- `CS340_Project_Two_README.docx` — technical documentation and functionality screenshots.
- `Grazioso Salvare Logo.png` — dashboard branding asset.

Database credentials should be configured locally and must not be committed to the public repository.

## Technologies Used

Python, MongoDB, PyMongo, Jupyter Notebook, Dash, Plotly, Pandas, Dash Leaflet, Model-View-Controller architecture, and GitHub.

## Acknowledgments

Developed using SNHU course materials, the provided animal shelter dataset, and AI assistance for software development, documentation, and troubleshooting.
