# index.html
<!DOCTYPE html>
<html lang="he">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Course Management System</title>
    <!-- Include Tailwind CSS -->
    <link href="https://cdn.tailwindcss.com" rel="stylesheet">
    <!-- Custom styles -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');
        
        body, html {
            font-family: 'Inter', sans-serif;
            margin: 0;
            padding: 0;
        }
        
        .bg-slate-50 { background-color: #f8fafc; }
        .text-slate-900 { color: #1e293b; }
        .primary-bg-gradient {
            background: linear-gradient(to bottom, #2563eb 0%, #10b981 100%);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent; 
        }
        
        /* Add more styles as needed */
    </style>
</head>
<body class="bg-slate-50">
    <header class="p-4 bg-primary-bg-gradient text-white flex justify-between items-center">
        <h1 class="text-2xl font-bold primary-bg-gradient">Course Management System</h1>
        <!-- Add navigation links here -->
    </header>
    
    <main class="container mx-auto p-8">
        <!-- Main content of the course management system goes here -->
        
        <!-- Example: Courses Section -->
        <section class="mt-8">
            <h2 class="text-xl font-bold">Courses</h2>
            <!-- Course cards go here -->
        </section>
    </main>
    
    <!-- Footer section -->
    <footer class="p-4 text-center bg-slate-50">
        <p>&copy; 2023 Course Management System. All rights reserved.</p>
    </footer>

    <!-- Include React scripts and your application here -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="/path/to/your/react-app.js"></script>
</body>
</html>
