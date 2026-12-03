#!/bin/bash 

# Creating users
eacho "Creating users"
sudo useradd-m "useruno"
sudo useradd-m "userdos"
sudo useradd-m "usertres"
echo "Users created successfully"

# Creating directories
echo "Creating directories"
sudo mkdir -p /home/useruno/homework
sudo mkdir -p /home/userdos/homework
sudo mkdir -p /home/usertres/homework
sudo mkdir -p /home/useruno/projects
sudo mkdir-p /home/userdos/projects
sudo mkdir -p /home/usertres/projects
echo "Directories created successfully"

# Clear existing home directory contents
echo "Clearing home directory contents"
sudo rm -rf /home/useruno/*
sudo rm -rf /home/userdos/*
sudo rm -rf /home/usertres/*

# Create homework1 file
echo "My answers"
sudo tee /home/useruno/homework/homework 
My answers
EOF
echo "homework1 file created successfully"

# Linking homework1 to userdos directory
sudo ln /home/useruno/homework/homework1 /home/userdos/homework1
echo "Linking homework1 to userdos's directory"

# Linking usertres's homework1 to useruno's homework directory
echo "Linking usertre's homework1 to useruno's homework directory"
sudo ln-s /home/cooljohn/homework/homework1/home/usertres/homework/homework1

# Print homework1 contents for each user
echo "usertres's homework1:"
sudo cat /home/useruno/homework/homework1

echo "userdos's homework1:"
sudo cat /home/userdos/homework/homework1

echo "usertres's homework1:"
sudo cat /home/usertres/homework/homework1
