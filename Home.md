# TUK Lost and Found Information System
# Overview
The Lost and Found Information System is a web-based application that provides an efficient and user-friendly online platform for individuals to post information about lost and found items. The system aims to facilitate the reuniting of lost items with their rightful owners and enhance communication between those who have lost items and those who have found them. This wiki serves as a comprehensive guide to understand the project's features, functionalities, and how to contribute.

# Table of Contents
1. •Getting Started
1. •Installation
1. •Deployment
1. •Features
1. •Management Site
1. •Public Site
1. •Contributing
1. •Development Setup
1. •Bug Reports and Feature Requests
1. •License

# Getting Started
1. Download and Install any local web server such as XAMPP.
2. Download the source code zip file from my github.

# Installation
To install and run the Lost and Found Information System on your local environment,follow the following instructions:

1. Open your XAMPP Control Panel and start Apache and MySQL.
2. Extract the downloaded source code zip file.
3. Copy the extracted source code folder and paste it into the XAMPP's "htdocs" directory.
4. Browse the PHPMyAdmin in a browser. i.e. http://localhost/phpmyadmin
5. Create a new database named lfis_db.
6. Import the provided SQL file. The file is known as lfis_db.sql located inside the database folder
# Deployment
To deploy the Lost and Found Information System to a live server or cloud platform do the following:

1. Choose a Web Hosting Provider: Select a web hosting provider that meets your requirements in terms of server resources, supported technologies (PHP, MySQL), and budget.

2. Prepare the Project Files: Ensure that you have all the necessary project files, including the PHP files, MySQL database schema, CSS, JavaScript, and any other assets.

3. Set up the Database: Create a new MySQL database on your live server and import the database schema from the project's MySQL file. Make sure to update the database connection credentials in the project files to match the live server's database settings.

4. Configure the Server Environment: Ensure that your hosting server supports PHP and MySQL. Verify that the PHP version matches the requirements of your project.

5. Upload the Project Files: Use an FTP client or the hosting provider's file manager to upload the project files to the server. Place the files in the appropriate directories, such as the web root or a subdirectory.

6. Set File Permissions: Ensure that the necessary files and directories have the correct permissions for the web server to access and execute them.

7. Update Configuration Files: Update any configuration files (e.g., database connection settings) to reflect the live server environment.

8. Run the Application: Access the URL of your live server in a web browser to run the application. Check if the homepage loads without any errors.

9. Test the Functionality: Test the various features and functionalities of the application thoroughly on the live server to ensure that everything is working correctly.

10. Secure the Application: Implement security measures, such as validating user input, protecting against SQL injection, and securing user authentication.

11. Configure Email and Messaging: If your application involves sending emails or messages, configure the email settings on the live server.

12. Domain Setup (Optional): If you have a custom domain, configure the domain to point to your live server.

13. Backup and Version Control: Ensure that you have backups of your project files and databases in case of any issues during deployment.

# Features
The Lost and Found Information System comprises two main modules: the Management Site and the Public Site. Below is an overview of their features.

## A.Management Site
The Management Site is accessible only to authorized administrators and staff users. It provides the following functionalities:

1.      User authentication: Administrators and staff users must log in to access the Management Site.
1. 	Dashboard: An overview of essential system information, such as the number of items posted, categories, and messages.
1. 	Category Management: Administrators can add, view, update, and delete item categories.
1. 	Item Management: Administrators can add, view, update, and delete lost and found items.
1. 	User Management: Administrators can manage user accounts, including adding, viewing, updating, and deleting users.
1. 	Messages Management: Administrators can view and manage messages or inquiries sent through the Public Site.
1. 	Page Management: Administrators can update content on the Public Site, such as the home page and the "About Us" page.
1. 	System Configuration: Administrators can update system-wide information, such as contact details and organization name.
## B.Public Site
The Public Site is accessible to all visitors. It provides the following functionalities:

1. 	View All Published Lost and Found Items: A comprehensive list of all published lost and found items, including detailed information.
1. 	Filter Items by Category: Visitors can filter items based on their category of interest.
1. 	Post Found Item: Visitors can post information about items they have found and wish to return to their rightful owners (subject to approval).
1. 	"About Us" Page: Information about the Lost and Found Information System's mission and organization.
1. 	Contact Information: Multiple ways to get in touch with the system administrators for inquiries or assistance.
# Contributing
We welcome contributions to the Lost and Found Information System project;https://github.com/Bryanosoro/softwaredev.wiki.git

# Development Setup
For developers interested in contributing code,do so through; https://github.com/Bryanosoro/softwaredev

# Bug Reports and Feature Requests
If you encounter any bugs or have feature requests, please submit them through the GitHub Issues page;https://github.com/Bryanosoro/softwaredev

# License
The Lost and Found Information System is open-source software licensed under the MIT License. Feel free to use, modify, and distribute it in accordance with the terms of the license.

For more detailed documentation and guides, please visit the project's GitHub repository here.https://github.com/Bryanosoro/softwaredev.
