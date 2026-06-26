<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JobPortal - Find Your Dream Job</title>
<script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-slate-100">

<!-- Navbar -->
<nav class="bg-white shadow-md sticky top-0">
    <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-3xl font-bold text-blue-600">
            JobPortal
        </h1>

        <ul class="hidden md:flex gap-8 font-medium">
            <li><a href="#" class="hover:text-blue-600">Home</a></li>
            <li><a href="#" class="hover:text-blue-600">Jobs</a></li>
            <li><a href="#" class="hover:text-blue-600">Companies</a></li>
            <li><a href="#" class="hover:text-blue-600">Contact</a></li>
        </ul>

        <div class="flex gap-3">
            <button class="px-4 py-2 border border-blue-600 text-blue-600 rounded-lg">
                Login
            </button>

            <button class="px-4 py-2 bg-blue-600 text-white rounded-lg">
                Register
            </button>
        </div>
    </div>
</nav>

<!-- Hero -->
<section class="bg-gradient-to-r from-blue-700 to-indigo-700 text-white py-20">
    <div class="max-w-6xl mx-auto px-6 text-center">

        <h2 class="text-5xl font-bold mb-4">
            Find Your Dream Job Today
        </h2>

        <p class="text-lg mb-8">
            Explore thousands of opportunities from top companies.
        </p>

        <div class="bg-white p-4 rounded-xl flex flex-col md:flex-row gap-4">

            <input
            type="text"
            placeholder="Job title..."
            class="flex-1 border p-3 rounded-lg text-black">

            <input
            type="text"
            placeholder="Location..."
            class="flex-1 border p-3 rounded-lg text-black">

            <button
            class="bg-blue-600 text-white px-8 py-3 rounded-lg">
                Search Jobs
            </button>

        </div>

    </div>
</section>

<!-- Statistics -->
<section class="max-w-6xl mx-auto py-10 px-6">
    <div class="grid md:grid-cols-4 gap-6">

        <div class="bg-white p-6 rounded-xl shadow">
            <h3 class="text-gray-500">Total Jobs</h3>
            <p class="text-3xl font-bold text-blue-600">5,000+</p>
        </div>

        <div class="bg-white p-6 rounded-xl shadow">
            <h3 class="text-gray-500">Companies</h3>
            <p class="text-3xl font-bold text-green-600">800+</p>
        </div>

        <div class="bg-white p-6 rounded-xl shadow">
            <h3 class="text-gray-500">Candidates</h3>
            <p class="text-3xl font-bold text-purple-600">20K+</p>
        </div>

        <div class="bg-white p-6 rounded-xl shadow">
            <h3 class="text-gray-500">Remote Jobs</h3>
            <p class="text-3xl font-bold text-orange-600">1,200+</p>
        </div>

    </div>
</section>

<!-- Job Listings -->
<section class="max-w-7xl mx-auto px-6 py-10">

    <div class="flex justify-between items-center mb-8">
        <h2 class="text-4xl font-bold">
            Latest Job Openings
        </h2>

        <select id="categoryFilter" class="border p-3 rounded-lg">
            <option value="">All Categories</option>
            <option value="Frontend">Frontend</option>
            <option value="Backend">Backend</option>
            <option value="Full Stack">Full Stack</option>
            <option value="UI/UX">UI/UX</option>
        </select>
    </div>

    <div id="jobsGrid" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <!-- Jobs injected here -->
    </div>

    <div id="jobsStatus" class="text-center text-gray-600 mt-6"></div>
</section>

<!-- Footer -->
<footer class="bg-slate-900 text-white mt-16">
    <div class="max-w-7xl mx-auto px-6 py-10">

        <div class="grid md:grid-cols-4 gap-8">

            <div>
                <h3 class="text-2xl font-bold mb-3">
                    JobPortal
                </h3>
                <p>
                    Helping candidates find the best career opportunities.
                </p>
            </div>

            <div>
                <h4 class="font-bold mb-3">Quick Links</h4>
                <ul class="space-y-2">
                    <li><a href="#">Home</a></li>
                    <li><a href="#">Jobs</a></li>
                    <li><a href="#">Companies</a></li>
                </ul>
            </div>

            <div>
                <h4 class="font-bold mb-3">Categories</h4>
                <ul class="space-y-2">
                    <li>Frontend</li>
                    <li>Backend</li>
                    <li>Full Stack</li>
                </ul>
            </div>

            <div>
                <h4 class="font-bold mb-3">Contact</h4>
                <p>Email: puspakchhatoi012gmail.com</p>
                <p>Phone: +91 9777520784</p>
            </div>

        </div>

        <div class="border-t border-gray-700 mt-8 pt-6 text-center">
            © 2026 JobPortal. All Rights Reserved.
        </div>

    </div>
</footer>

</body>
</html>
