
<!DOCTYPE html>
<html>
<head>
	<title>My Webpage</title>
	<meta charset="UTF-8">
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<link rel="stylesheet" href="styles.css">
</head>
<body>
	<header>
		<h1>Hemanta Panthi</h1>
		<nav>
			<ul>
				<li><a href="#">Home</a></li>
				<li><a href="#">About</a></li>
				<li><a href="#">Contact</a></li>
			</ul>
		</nav>
	</header>
	<main>
		<h2>About Me</h2>
		<p> Introduce oneself.</p>
		<img src="profile.jpg" alt="Profile picture">
		<h2>Contact Me</h2>
		<form>
			<label for="name">Name:</label>
			<input type="text" id="name" name="name" required>
			<label for="email">Email:</label>
			<input type="email" id="email" name="email" required>
			<label for="message">Message:</label>
			<textarea id="message" name="message" rows="5" required></textarea>
			<button type="submit">Send</button>
		</form>
	</main>
	<footer>
		<p>&copy; 2023 My Webpage. All rights reserved.</p>
	</footer>
</body>
</html>
