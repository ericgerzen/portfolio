<script>
    // We can add any JavaScript logic here later if needed
    // (e.g., for a contact form or animations)
</script>

<!--
  This is the main container for your entire page.
  All Tailwind classes have been moved to the <style> block below.
-->
<div class="page-container">

    <!-- === HERO SECTION === -->
    <section class="hero-section">
        <!-- Header: Logo and Socials -->
        <header class="hero-header">
            <!-- Logo -->
            <a href="/crespo" aria-label="Felipe" class="logo">
                <img src="/eg.png" alt="EG Logo" />
            </a>

            <!-- Social Media Links -->
            <nav class="social-links">
                <!-- Instagram -->
                <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="social-link">
                    <img src="/instagram.png" alt="Instagram" />
                </a>
                <!-- LinkedIn -->
                <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer" class="social-link">
                    <img src="/linkedin.png" alt="LinkedIn" />
                </a>
                <!-- GitHub -->
                <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="social-link">
                    <img src="/github.png" alt="GitHub" />
                </a>
                <!-- Facebook -->
                <a href="https://facebook.com" target="_blank" rel="noopener noreferrer" class="social-link">
                    <img src="/facebook.png" alt="Facebook" />
                </a>
            </nav>
        </header>

        <!-- Main Content: Intro Text and Image -->
        <main class="hero-main">
            <div class="hero-content-wrapper">

                <!-- Text Content -->
                <div class="text-content">
                    <p class="subtitle">
                        Hi I'm
                    </p>
                    <h1 class="title-gradient">
                        Eric Gerzenstein
                    </h1>
                    <p class="title-desc">
                        Back end developer
                    </p>
                </div>

                <!-- Profile Image -->
                <div class="profile-image-wrapper">
                    <img
                            src="eric.png"
                            alt="Eric Gerzenstein"
                            class="profile-image"
                    />
                </div>

            </div>
        </main>
    </section>
    <!-- === END HERO SECTION === -->

    <!-- === ABOUT ME SECTION === -->
    <section class="about-section">
        <div class="about-wrapper">
            <!-- About Me Text -->
            <div class="about-text">
                <h2>About me</h2>
                <p>
                    I’m an 18 year old student at ORT Belgrano, in the IT specialty
                    given my passion for coding. For the last three years, i have
                    been learning a lot about programming and computer science, and
                    have taken a keen interest in back-end development. I've also
                    taken part in three different school projects, as well as having
                    competed in the national mathematics olympiads, having reached
                    the final, national stage three times.
                </p>
                <p>
                    In the future, I aim to study computer science and use my knowledge
                    to create useful solutions to real world problems.
                </p>
                <p>
                    I also am proficient in both Spanish and English, as well as having
                    some basic knowledge of Portuguese and Russian.
                </p>
                <p>
                    In my free time, I like playing the guitar, going to the gym, and
                    playing chess online.
                </p>
            </div>

            <!-- Image Container -->
            <div class="about-image-container">
                <img src="/ericgustos.png" alt="About me photos" class="about-img" />
            </div>
        </div>
    </section>
    <!-- === END ABOUT ME SECTION === -->

    <!-- === PROJECTS SECTION === -->
    <section class="projects-section">
        <div class="projects-wrapper">
            <h2>Projects</h2>
            <div class="projects-grid">

                <!-- Project Card 1: LEXI -->
                <div class="project-card">
                    <div class="project-header lexi-header">
                        <img src="/reflexmaster.png" alt="reflexmaster Logo" />
                    </div>
                    <div class="project-content">
                        <h3>Reflex Master</h3>
                        <p>
                            A physical game made to help
                            people train their reflex speed.
                        </p>
                    </div>
                </div>

                <!-- Project Card 2: LearnHub -->
                <div class="project-card">
                    <div class="project-header learnhub-header">
                        <img src="/formai.png" alt="FormAI Logo" />
                    </div>
                    <div class="project-content">
                        <h3>FormAI</h3>
                        <p>
                            AI web application that helps
                            the user correct their posture
                            when performing a physical exercise.
                        </p>
                    </div>
                </div>

                <!-- Project Card 3: DermaScan -->
                <div class="project-card">
                    <div class="project-header dermascan-header">
                        <img src="/techmarketba.png" alt="TechMarketBA Logo" />
                    </div>
                    <div class="project-content">
                        <h3>TechMarketBA</h3>
                        <p>
                            E-commerce platform for buying
                            and selling used technology
                            products in Buenos Aires.
                        </p>
                    </div>
                </div>

            </div>
        </div>
    </section>
    <!-- === END PROJECTS SECTION === -->
    <!-- === SOFT SKILLS SECTION === -->
    <section class="soft-skills-section">
        <div class="soft-skills-wrapper">
            <h2>Soft Skills</h2>
            <div class="soft-skills-grid">

                <div class="soft-skill-card">
                    <div class="soft-icon-container">
                        <img src="/approved.png" alt="Checkmark Icon" />
                    </div>
                    <h3>Problem-Solving Capacity</h3>
                </div>

                <div class="soft-skill-card">
                    <div class="soft-icon-container">
                        <img src="/idea.png" alt="Lightbulb Icon" />
                    </div>
                    <h3>Creativity</h3>
                </div>

                <div class="soft-skill-card">
                    <div class="soft-icon-container">
                        <img src="/clock.png" alt="Clock Icon" />
                    </div>
                    <h3>Time Management</h3>
                </div>

                <div class="soft-skill-card">
                    <div class="soft-icon-container">
                        <img src="/strong.png" alt="Flexed Arm Icon" />
                    </div>
                    <h3>Work under pressure</h3>
                </div>

                <div class="soft-skill-card">
                    <div class="soft-icon-container">
                        <img src="/brain.png" alt="Brain Icon" />
                    </div>
                    <h3>Critical Thinking</h3>
                </div>

                <div class="soft-skill-card">
                    <div class="soft-icon-container">
                        <img src="/chat.png" alt="Speech Bubble Icon" />
                    </div>
                    <h3>Teamwork</h3>
                </div>

            </div>
        </div>
    </section>
    <!-- === END SOFT SKILLS SECTION === -->
    <!-- === SKILLS & TOOLS SECTION === -->
    <section class="skills-section">
        <div class="skills-wrapper">
            <!-- Skills Column -->
            <div class="skills-column">
                <h2>Skills</h2>
                <ul class="skills-list">
                    <li><img src="/html.png" alt="HTML Icon"> HTML</li>
                    <li><img src="/typescript.png" alt="CSS Icon"> Typescript</li>
                    <li><img src="/javascript.png" alt="JavaScript Icon"> JavaScript</li>
                    <li><img src="/python.png" alt="Python Icon"> Python</li>
                    <li><img src="/svelte.png" alt="React Icon"> Svelte</li>
                </ul>
            </div>
            <!-- Tools Column -->
            <div class="skills-column">
                <h2>Tools</h2>
                <ul class="skills-list">
                    <li><img src="/github.png" alt="GitHub Icon"> GitHub</li>
                    <li><img src="/vsc.png" alt="VS Code Icon"> Visual Studio Code</li>
                    <li><img src="/webstorm.png" alt="Figma Icon"> Webstorm</li>
                    <li><img src="/pgadmin.png" alt="Google Colab Icon"> PG Admin</li>
                    <li><img src="/postman.png" alt="Expo Go Icon"> Postman</li>
                </ul>
            </div>
        </div>
    </section>
    <!-- === END SKILLS & TOOLS SECTION === -->
    <!-- === LANGUAGES SECTION === -->
    <section class="languages-section">
        <div class="languages-wrapper">
            <h2 class="languages-title">Languages</h2>

            <div class="languages-grid">

                <div class="language-item">
                    <div class="flag-container">
                        <img src="/spanish.png" alt="Spanish Flag" />
                    </div>
                    <p class="language-name">Español</p>
                </div>

                <div class="language-item">
                    <div class="flag-container">
                        <img src="/english.png" alt="UK Flag" />
                    </div>
                    <p class="language-name">English</p>
                </div>

                <div class="language-item">
                    <div class="flag-container">
                        <img src="/portugués.png" alt=" Flag" />
                    </div>
                    <p class="language-name">Português</p>
                </div>

            </div>
        </div>
    </section>
    <!-- === CONTACT SECTION === -->
    <section class="contact-section">
        <div class="contact-wrapper">
            <!-- Contact Form -->
            <div class="contact-form-container">
                <h2>Contact me</h2>
                <!-- Added on:submit|preventDefault to stop the form from submitting -->
                <form class="contact-form" on:submit|preventDefault>
                    <div class="form-group">
                        <label for="email">E-mail</label>
                        <input type="email" id="email" name="email" />
                    </div>
                    <div class="form-group">
                        <label for="message">Message</label>
                        <textarea id="message" name="message" rows="5"></textarea>
                    </div>
                    <button type="submit" class="send-button">Send</button>
                </form>
            </div>
            <!-- Contact Image -->
            <div class="contact-image-container">
                <!-- Make sure you have this image in your static/public folder! -->
                <img src="/contact.png" alt="Contact Icon" class="contact-image" />
            </div>
        </div>
    </section>
    <!-- === END CONTACT SECTION === -->

    <!-- === FOOTER === -->
    <footer>
        <!-- Footer Socials -->
        <nav class="footer-socials">
            <a href="https://instagram.com" target="_blank" rel="noopener noreferrer" class="footer-icon-link">
                <img src="/instagram.png" alt="Instagram" />
            </a>
            <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer" class="footer-icon-link">
                <img src="/linkedin.png" alt="LinkedIn" />
            </a>
            <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="footer-icon-link">
                <img src="/github.png" alt="GitHub" />
            </a>
            <a href="https://facebook.com" target="_blank" rel="noopener noreferrer" class="footer-icon-link">
                <img src="/facebook.png" alt="Facebook" />
            </a>
        </nav>

        <!-- Copyright -->
        <p class="copyright">© Eric Gerzenstein 2025</p>

        <!-- Footer Logo -->
        <a href="/" aria-label="Home" class="footer-icon-link">
            <img src="/eg.png" alt="EG Logo" />
        </a>
    </footer>
    <!-- === END FOOTER === -->

</div>

<style>
    /* Import Montserrat font */
    @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;700&display=swap');

    /* Global Styles */
    :global(body) {
        margin: 0;
        font-family: 'Montserrat', sans-serif;
    }

    .page-container {
        min-height: 100vh;
        background-color: #f7fafc;
        color: #1a202c; /* text-gray-900 */
    }

    /* Hero Section */
    .hero-section {
        height: 100vh;
        width: 100%;
        padding: 1.5rem; /* p-6, slightly smaller for mobile */
        display: flex;
        flex-direction: column;
        box-sizing: border-box; /* Ensures padding doesn't break layout */
    }

    .hero-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        width: 100%;
    }

    /* Logo */
    .logo {
        display: block;
        width: 3.5rem;  /* Smaller base size for mobile */
        height: 3.5rem; /* Smaller base size for mobile */
    }

    .logo img {
        width: 100%;
        height: 100%;
        border-radius: 9999px; /* rounded-full */
    }

    /* Social Links */
    .social-links {
        display: flex;
        align-items: center;
        gap: 0.5rem; /* space-x-2, smaller gap for mobile */
    }

    .social-link {
        width: 4rem;  /* Increased base size */
        height: 4rem; /* Increased base size */
        border-radius: 9999px; /* rounded-full */
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 0.125rem; /* p-0.5 */
        transition: opacity 0.2s;
    }

    .social-link:hover {
        opacity: 0.8; /* hover:opacity-80 */
    }

    .social-link img {
        width: 80%; /* Slightly smaller than parent for padding */
        height: 80%;
        object-fit: contain;
    }

    /* Hero Main Content */
    .hero-main {
        flex-grow: 1; /* flex-grow */
        display: flex;
        align-items: center;
        justify-content: center;
        width: 100%;
    }

    .hero-content-wrapper {
        display: flex;
        flex-direction: column-reverse; /* flex-col-reverse */
        align-items: center;
        justify-content: space-between;
        width: 100%;
        max-width: 72rem; /* max-w-6xl */
        margin: 0 auto;
        gap: 3rem; /* gap-12 */
    }

    /* Text Content */
    .text-content {
        text-align: center; /* text-center */
        margin-left: -50px;
    }

    .subtitle {
        font-size: 1.5rem; /* text-2xl */
        line-height: 2rem;
        color: #4a5568; /* text-gray-700 */
    }

    .title-gradient {
        font-size: 3rem; /* text-5xl */
        line-height: 1.1;
        font-weight: 700; /* font-bold */
        margin-top: 0.5rem; /* my-2 */
        margin-bottom: 0.5rem; /* my-2 */

        /* Gradient Text Effect */
        background-image: linear-gradient(to right, #ef4444, #3b82f6); /* from-red-500 to-blue-600 */
        -webkit-background-clip: text;
        background-clip: text;
        color: transparent;
    }

    .title-desc {
        font-size: 1.5rem; /* text-2xl */
        line-height: 2rem;
        color: #2d3748; /* text-gray-800 */
    }

    /* Profile Image */
    .profile-image-wrapper {
        /* This div is the parent */
    }

    .profile-image {
        width: 15rem; /* w-60 */
        height: 15rem; /* h-60 */
        border-radius: 9999px; /* rounded-full */
        object-fit: cover;
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05); /* shadow-lg */
        /* Removed the border style as it was removed from the HTML */
    }

    /* === About Me Section Styles === */
    .about-section {
        min-height: 100vh;
        width: 100%;
        padding: 2rem;
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        background-color: #f7fafc;
    }

    .about-wrapper {
        display: flex;
        flex-direction: column; /* Mobile-first: text on top of images */
        align-items: center;
        justify-content: space-between;
        width: 100%;
        max-width: 72rem; /* max-w-6xl */
        margin: 0 auto;
        gap: 3rem; /* gap-12 */
    }

    .about-text {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 1.5rem; /* Space between paragraphs */
        max-width: 600px; /* Limits text width for readability */
    }

    .about-text h2 {
        font-size: 3rem; /* text-5xl */
        font-weight: 700; /* font-bold */
        color: #1a202c;
        margin: 0; /* Remove default margin */
    }

    .about-text p {
        font-size: 1rem; /* text-base, reduced from 1.125rem */
        line-height: 1.6; /* Adjusted line-height */
        color: #4a5568; /* text-gray-700 */
        margin: 0; /* Remove default margin */
    }

    .about-image-container {
        flex: 1;
        width: 100%;
        max-width: 600px;
    }

    .about-img {
        width: 100%;
        height: auto; /* Maintain aspect ratio */
        object-fit: cover;
        border-radius: 0.5rem; /* rounded-lg */
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06); /* shadow-md */
    }

    /* === Projects Section Styles === */
    .projects-section {
        min-height: 100vh;
        width: 100%;
        padding: 4rem 2rem; /* Added more vertical padding */
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        background-color: #f7fafc; /* A very light gray background */
    }

    .projects-wrapper {
        width: 100%;
        max-width: 72rem; /* max-w-6xl */
        margin: 0 auto;
    }

    .projects-wrapper h2 {
        font-size: 3rem; /* text-5xl */
        font-weight: 700; /* font-bold */
        color: #1a202c;
        margin: 0 0 3rem 0; /* Remove top margin, add bottom margin */
    }

    .projects-grid {
        display: grid;
        grid-template-columns: 1fr; /* Mobile-first: 1 column */
        gap: 2rem;
    }

    .project-card {
        background-color: #ffffff;
        border-radius: 1.5rem; /* rounded-3xl */
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05); /* shadow-lg */
        overflow: hidden;
        display: flex;
        flex-direction: column;
    }

    .project-header {
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 2.5rem;
        height: 220px; /* Fixed height for alignment */
        box-sizing: border-box;
    }

    .project-header img {
        height: 120px; /* Fixed logo height */
        width: auto;
        object-fit: contain;
    }

    /* Specific card header styles */
    .lexi-header {
        background-color: #2276A5; /* Light blue from image */
    }
    .learnhub-header {
        background-color: #1A92EB; /* Dark blue from image */
    }
    .dermascan-header {
        background-color: #ffffff; /* White background */
    }
    .dermascan-header img {
        height: 60px; /* DermaScan logo is smaller/wider */
    }


    .project-content {
        padding: 2rem;
        flex-grow: 1; /* Allows content to fill space */
    }

    .project-content h3 {
        font-size: 2.25rem; /* text-4xl */
        font-weight: 700;
        margin: 0 0 1rem 0;
        color: #1a202c;
        text-align: center; /* Centered project title */
    }

    .project-content p {
        font-size: 1.125rem; /* text-lg, made bigger */
        line-height: 1.7; /* Adjusted line height */
        color: #4a5568; /* text-gray-700 */
        margin: 0;
    }

    /* === Skills & Tools Section Styles === */
    .skills-section {
        min-height: 100vh;
        width: 100%;
        padding: 4rem 2rem;
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        background-color: #f7fafc; /* White background */
    }

    .skills-wrapper {
        width: 100%;
        max-width: 72rem; /* max-w-6xl */
        margin: 0 auto;
        display: flex;
        flex-direction: column; /* Mobile-first: stack columns */
        gap: 3rem;
    }

    .skills-column h2 {
        font-size: 3rem; /* text-5xl */
        font-weight: 700; /* font-bold */
        color: #1a202c;
        margin: 0 0 2rem 0; /* Bottom margin */
    }

    .skills-list {
        list-style: none;
        padding: 0;
        margin: 0;
        display: grid;
        grid-template-columns: 1fr; /* 1 column on mobile */
        gap: 1.5rem;
    }

    .skills-list li {
        display: flex;
        align-items: center;
        gap: 1.5rem;
        background-color: #ffffff;
        border: 1px solid #e2e8f0; /* Light border */
        padding: 1rem 1.5rem;
        border-radius: 1rem; /* rounded-xl */
        font-size: 1.25rem; /* text-xl */
        font-weight: 500;
        color: #2d3748;
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06); /* shadow-md */
    }

    .skills-list li img {
        width: 40px;
        height: 40px;
        object-fit: contain;
    }

    /* === Contact Section Styles === */
    .contact-section {
        min-height: 100vh;
        width: 100%;
        padding: 4rem 2rem;
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        background-color: #f7fafc; /* Light gray background */
    }

    .contact-wrapper {
        width: 100%;
        max-width: 72rem; /* max-w-6xl */
        margin: 0 auto;
        display: flex;
        flex-direction: column-reverse; /* Form below image on mobile */
        align-items: center;
        gap: 3rem;
    }

    .contact-form-container {
        flex: 1;
        width: 100%;
        max-width: 600px;
    }

    .contact-form-container h2 {
        font-size: 3rem; /* text-5xl */
        font-weight: 700; /* font-bold */
        color: #1a202c;
        margin: 0 0 2rem 0; /* Bottom margin */
    }

    .contact-form {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    .form-group {
        display: flex;
        flex-direction: column;
    }

    .form-group label {
        font-size: 1rem;
        color: #4a5568;
        margin-bottom: 0.5rem;
        font-weight: 500;
    }

    .form-group input,
    .form-group textarea {
        padding: 1rem;
        border: 1px solid #cbd5e0;
        border-radius: 0.75rem; /* rounded-xl */
        font-size: 1rem;
        font-family: 'Montserrat', sans-serif;
        background-color: #ffffff;
    }

    .form-group textarea {
        resize: vertical;
    }

    .send-button {
        background-color: #3b82f6; /* Blue */
        color: white;
        font-size: 1.125rem;
        font-weight: 700;
        padding: 1rem 2rem;
        border: none;
        border-radius: 0.75rem; /* rounded-xl */
        cursor: pointer;
        transition: opacity 0.2s;
        width: auto;
        align-self: flex-start; /* Don't stretch button */
    }

    .send-button:hover {
        opacity: 0.9;
    }

    .contact-image-container {
        flex: 1;
        display: flex;
        align-items: center;
        justify-content: center;
        width: 100%;
        max-width: 500px;
    }

    .contact-image {
        width: 100%;
        height: auto;
        object-fit: contain;
    }

    /* === Footer Styles === */
    footer {
        background-color: #374151; /* Dark Gray */
        padding: 3rem 2rem;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 2rem; /* Space between items */
    }

    .footer-socials {
        display: flex;
        justify-content: center;
        gap: 1.5rem; /* Space between icons */
    }

    .copyright {
        color: #e5e7eb; /* Light gray text */
        font-size: 1rem;
        margin: 0;
    }

    .footer-icon-link {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 3.5rem; /* 56px */
        height: 3.5rem; /* 56px */
        background-color: #3b82f6; /* Blue */
        border-radius: 9999px; /* rounded-full */
        transition: opacity 0.2s;
    }

    .footer-icon-link:hover {
        opacity: 0.8;
    }



    /* --- Responsive --- */

    /* sm: breakpoint (640px) */
    @media (min-width: 640px) {
        .hero-section {
            padding: 2rem; /* p-8, larger padding for larger screens */
        }

        .logo {
            width: 4rem; /* sm:w-16 */
            height: 4rem; /* sm:h-16 */
        }

        .social-links {
            gap: 1rem; /* sm:space-x-4 */
        }

        .social-link {
            width: 5rem; /* Increased size for sm screens */
            height: 5rem;
        }

        .subtitle {
            font-size: 1.875rem; /* sm:text-3xl */
            line-height: 2.25rem;
        }

        .title-gradient {
            font-size: 4.5rem; /* sm:text-7xl */
            line-height: 1;
        }

        .title-desc {
            font-size: 1.875rem; /* sm:text-3xl */
            line-height: 2.25rem;
        }

        .profile-image {
            width: 20rem; /* sm:w-80 */
            height: 20rem; /* sm:h-80 */
        }

        /* About Me Responsive */
        .about-text h2 {
            font-size: 4.5rem; /* sm:text-7xl */
        }

        .about-text p {
            font-size: 1.125rem; /* sm:text-lg, reduced from 1.25rem */
        }

        /* Projects Responsive */
        .projects-wrapper h2 {
            font-size: 4.5rem; /* sm:text-7xl */
        }

        /* Skills Responsive */
        .skills-column h2 {
            font-size: 4.5rem; /* sm:text-7xl */
        }

        /* Contact Responsive */
        .contact-form-container h2 {
            font-size: 4.5rem; /* sm:text-7xl */
        }
    }

    /* md: breakpoint (768px) */
    @media (min-width: 768px) {
        .hero-content-wrapper {
            flex-direction: row; /* md:flex-row */
        }

        .text-content {
            text-align: left; /* md:text-left */
            flex-shrink: 0; /* Prevents this flex item from shrinking */
        }

        /* About Me Responsive */
        .about-wrapper {
            flex-direction: row; /* Side-by-side layout */
            align-items: flex-start; /* Align to top */
        }

        /* Projects Responsive */
        .projects-grid {
            /* Still 1 column on tablets, which is fine */
            /* Or we could do 2 columns? Let's stick to 1 for simplicity. */
        }

        /* Skills Responsive */
        .skills-wrapper {
            flex-direction: row; /* Side-by-side columns on tablet+ */
            justify-content: space-between;
        }
        .skills-column {
            flex-basis: 48%; /* Each column takes up ~half */
            max-width: 48%;
        }

        /* Contact Responsive */
        .contact-wrapper {
            flex-direction: row; /* Side-by-side layout */
            align-items: center;
        }
        .contact-form-container {
            flex-basis: 50%;
        }
        .contact-image-container {
            flex-basis: 50%;
        }
    }

    /* lg: breakpoint (1024px) */
    @media (min-width: 1024px) {
        .projects-grid {
            grid-template-columns: repeat(3, 1fr); /* 3 columns on large screens */
        }

        .skills-wrapper {
            justify-content: space-around; /* Space them out a bit more */
        }

        .skills-column {
            flex-basis: 45%;
            max-width: 400px; /* Max width for readability */
        }
    }

    .soft-skills-section {
        min-height: auto; /* Allow height to fit content */
        width: 100%;
        padding: 4rem 2rem;
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        background-color: #f7fafc; /* Matches Projects BG for continuity, lets white cards pop */
    }

    .soft-skills-wrapper {
        width: 100%;
        max-width: 72rem;
        margin: 0 auto;
    }

    .soft-skills-wrapper h2 {
        font-size: 3rem;
        font-weight: 700;
        color: #1a202c;
        margin: 0 0 3rem 0;
        text-align: left; /* Aligns title to left as per standard, or center if preferred */
    }

    .soft-skills-grid {
        display: grid;
        grid-template-columns: 1fr; /* Mobile: 1 column */
        gap: 2rem;
    }

    .soft-skill-card {
        background-color: #ffffff;
        border-radius: 1.5rem; /* Rounded corners like the image */
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        padding: 2rem;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        text-align: center;
        transition: transform 0.2s ease-in-out;
        height: 100%; /* Ensures uniform height */
        box-sizing: border-box;
    }

    .soft-skill-card:hover {
        transform: translateY(-5px); /* Subtle lift effect on hover */
    }

    .soft-icon-container {
        width: 5rem;
        height: 5rem;
        margin-bottom: 1rem;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .soft-icon-container img {
        width: 100%;
        height: 100%;
        object-fit: contain;
    }

    .soft-skill-card h3 {
        font-size: 1.25rem;
        font-weight: 600; /* Semi-bold */
        color: #1a202c;
        margin: 0;
        line-height: 1.4;
    }

    /* Responsive adjustments for Soft Skills */
    @media (min-width: 640px) {
        .soft-skills-wrapper h2 {
            font-size: 4.5rem;
        }
    }

    @media (min-width: 768px) {
        .soft-skills-grid {
            grid-template-columns: repeat(2, 1fr); /* Tablet: 2 columns */
        }
    }

    @media (min-width: 1024px) {
        .soft-skills-grid {
            grid-template-columns: repeat(3, 1fr); /* Desktop: 3 columns (Like the image) */
        }
    }
    .languages-section {
        width: 100%;
        padding: 4rem 2rem; /* Consistent padding */
        display: flex;
        align-items: center;
        justify-content: center;
        box-sizing: border-box;
        background-color: #f7fafc; /* Light Gray background */
    }

    .languages-wrapper {
        width: 100%;
        max-width: 72rem;
        margin: 0 auto;
        display: flex;
        flex-direction: column;
    }

    .languages-title {
        font-size: 3rem; /* Starts large */
        font-weight: 700;
        margin: 0 0 10rem 0;

        /* Specific Red-to-Purple Gradient from image */
        background-image: linear-gradient(to right, #ef4444, #6366f1);
        -webkit-background-clip: text;
        background-clip: text;
        color: transparent;
    }

    .languages-grid {
        display: flex;
        justify-content: center; /* Center items in the row */
        gap: 10rem; /* Wide gap between flags */
        flex-wrap: wrap; /* Wrap to next line on small screens */
    }

    .language-item {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 1rem;
    }

    .flag-container {
        width: 8rem;  /* Size of the circle */
        height: 8rem;
        border-radius: 50%; /* Makes it a perfect circle */
        overflow: hidden;   /* Crops the image to the circle */
        box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        background-color: #fff; /* Fallback */
    }

    .flag-container img {
        width: 100%;
        height: 100%;
        object-fit: cover; /* Ensures flag covers the circle completely */
    }

    .language-name {
        font-size: 1.5rem; /* text-2xl */
        font-weight: 500;
        color: #1a202c;
        margin: 0;
    }

    /* Responsive adjustments */
    @media (min-width: 640px) {
        .languages-title {
            font-size: 4.5rem; /* Larger title on desktop */
        }
    }

    .about-text h2,
    .projects-wrapper h2,
    .soft-skills-wrapper h2,
    .skills-column h2,
    .contact-form-container h2,
    .languages-title {
        /* 1. The exact gradient from your Hero section */
        background-image: linear-gradient(to right, #ef4444, #3b82f6);

        /* 2. Clip the background to the text shape */
        -webkit-background-clip: text;
        background-clip: text;

        /* 3. Make the text transparent so the background shows through */
        color: transparent;

        /* 4. IMPORTANT: Fits the box to the text width so the gradient
           doesn't stretch across the empty whitespace of the page */
        display: inline-block;
    }

</style>

