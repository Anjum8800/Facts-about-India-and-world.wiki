/* Existing styles */

/* New styles for sidebar */
#sidebar {
    position: fixed;
    top: 0;
    left: -250px; /* Initially hide the sidebar off-screen */
    width: 250px;
    height: 100%;
    background-color: #f4f4f4;
    padding: 20px;
    transition: left 0.3s ease; /* Add transition for smooth sliding animation */
}

#sidebar ul {
    list-style-type: none;
    padding: 0;
}

#sidebar ul li {
    margin-bottom: 10px;
}

#sidebar ul li a {
    color: #333;
    text-decoration: none;
}

#sidebar ul li a:hover {
    text-decoration: underline;
}
