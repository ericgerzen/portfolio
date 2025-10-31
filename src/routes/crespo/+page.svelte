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
            <a href="/" aria-label="Home" class="logo">
                <img src="/fcs.png" alt="FCS Logo" />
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
                        Felipe Crespo Sendra
                    </h1>
                    <p class="title-desc">
                        Front end developer
                    </p>
                </div>

                <!-- Profile Image -->
                <div class="profile-image-wrapper">
                    <img
                            src="facha.png"
                            alt="Felipe Crespo Sendra"
                            class="profile-image"
                    />
                </div>

            </div>
        </main>
    </section>
    <!-- === END HERO SECTION === -->

    <!-- We will add the other sections below -->

</div>

<style>
    /* Global Styles */
    :global(body) {
        margin: 0;
        font-family: 'Montserrat', sans-serif; /* <-- This is the new font

    .page-container {
        min-height: 100vh;
        background-color: #ffffff;
        color: #1a202c; /* text-gray-900 */
    }

    /* Hero Section */
    .hero-section {
        height: 100vh;
        width: 100%;
        padding: 2rem; /* p-8 */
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
        width: 3.5rem; /* w-14 */
        height: 3.5rem; /* h-14 */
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
        gap: 0.75rem; /* space-x-3 */
    }

    .social-link {
        width: 2.75rem; /* w-11 */
        height: 2.75rem; /* h-11 */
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
        width: 100%;
        height: 100%;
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
    }

    .subtitle {
        font-size: 1.5rem; /* text-2xl */
        line-height: 2rem;
        color: #4a5568; /* text-gray-700 */
    }

    .title-gradient {
        font-size: 3rem; /* text-5xl */
        line-height: 1;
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
        border: 4px solid #f7fafc; /* border-4 border-gray-100 */
        box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05); /* shadow-lg */
    }

    /* --- Responsive --- */

    /* sm: breakpoint (640px) */
    @media (min-width: 640px) {
        .social-links {
            gap: 1rem; /* sm:space-x-4 */
        }

        .social-link {
            width: 3rem; /* sm:w-12 */
            height: 3rem; /* sm:h-12 */
        }

        .subtitle {
            font-size: 1.875rem; /* sm:text-3xl */
            line-height: 2.25rem;
        }

        .title-gradient {
            font-size: 4.5rem; /* sm:text-7xl */
        }

        .title-desc {
            font-size: 1.875rem; /* sm:text-3xl */
            line-height: 2.25rem;
        }

        .profile-image {
            width: 20rem; /* sm:w-80 */
            height: 20rem; /* sm:h-80 */
        }
    }

    /* md: breakpoint (768px) */
    @media (min-width: 768px) {
        .hero-content-wrapper {
            flex-direction: row; /* md:flex-row */
        }

        .text-content {
            text-align: left; /* md:text-left */
        }
    }

</style>