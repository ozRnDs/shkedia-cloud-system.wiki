# Shkedia - Secured Personal Photo Cloud System

## Overview
Today most people store their photos on commercial cloud systems that owned by Google, Apple and Microsoft.
Although the service is FREE we usually pay with the context itself. Personal images and videos are analyzed by those companies complex systems.
This project is aimed to create a backbone infrastructure that can be self hosted on multiple clouds or home-lab.

## MVP Features
1. Sync Images from Android - Upload images to the system using Kotlin writen app. The application will delete images that were already uploaded inorder to save space on the phone.
1. Encrypting Images and metadata - The Images are Encrypted and even the storage provider can't read them
1. Displaying Web App - Web application to display images only for validated users

## Future Features
1. Object Extraction - Using YOLOv7, extracting the objects in the images.
1. Face Extraction + Recognition - Using MTCNN + VGG2, extracting and embeddings faces from "person" objects


