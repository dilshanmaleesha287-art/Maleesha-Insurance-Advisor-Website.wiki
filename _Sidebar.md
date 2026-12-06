<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Maleesha Insurance Advisor | Secure Your Future</title>

<meta name="description" content="Explore life insurance, retirement planning, children's education and financial protection solutions with Maleesha Insurance Advisor.">

<style>
:root {
    --navy: #071b35;
    --blue: #102d50;
    --gold: #d7b45a;
    --light: #f5f7fa;
    --white: #ffffff;
    --text: #25354a;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    color: var(--text);
    background: var(--white);
    line-height: 1.7;
}

header {
    background: var(--navy);
    color: white;
    padding: 18px 7%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    font-size: 21px;
    font-weight: bold;
    color: var(--gold);
    letter-spacing: 1px;
}

nav {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 14px;
}

nav a:hover {
    color: var(--gold);
}

.lang-btn {
    background: var(--gold);
    border: none;
    padding: 9px 15px;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
}

.hero {
    min-height: 590px;
    background:
    linear-gradient(110deg, rgba(5,20,42,.96), rgba(12,47,83,.85)),
    linear-gradient(45deg,#183c64,#071b35);
    color: white;
    display: flex;
    align-items: center;
    padding: 80px 9%;
}

.hero-content {
    max-width: 760px;
}

.hero-label {
    color: var(--gold);
    letter-spacing: 3px;
    font-size: 13px;
    font-weight: bold;
}

.hero h1 {
    font-size: clamp(36px,5vw,58px);
    line-height: 1.2;
    margin: 22px 0;
}

.hero p {
    font-size: 17px;
    color: #dce5ef;
    max-width: 650px;
}

.btn {
    display: inline-block;
    background: var(--gold);
    color: var(--navy);
    padding: 13px 26px;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
    margin-top: 27px;
    border: none;
    cursor: pointer;
}

.btn:hover {
    background: white;
}

section {
    padding: 80px 8%;
}

.section-heading {
    text-align: center;
    margin-bottom: 45px;
}

.section-heading h2 {
    font-size: 32px;
    color: var(--navy);
    margin-bottom: 12px;
}

.section-heading p {
    color: #697789;
}

.gold-line {
    width: 65px;
    height: 4px;
    background: var(--gold);
    margin: 15px auto;
}

.plans {
    background: var(--light);
}

.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 24px;
}

.card {
    background: white;
    padding: 32px 25px;
    border-radius: 10px;
    border: 1px solid #e8edf3;
    border-bottom: 4px solid var(--gold);
    transition: .3s;
}

.card:hover {
    transform: translateY(-7px);
    box-shadow: 0 12px 30px rgba(0,0,0,.09);
}

.icon {
    font-size: 40px;
    margin-bottom: 17px;
}

.card h3 {
    color: var(--navy);
    margin-bottom: 12px;
}

.card p {
    color: #687586;
    font-size: 14px;
}

.about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.about-box {
    background: var(--navy);
    color: white;
    padding: 45px;
    border-radius: 12px;
    text-align: center;
}

.about-box .symbol {
    font-size: 65px;
    color: var(--gold);
}

.about h2 {
    color: var(--navy);
    font-size: 32px;
    margin-bottom: 20px;
}

.about p {
    color: #687586;
}

.features {
    background: var(--light);
}

.feature-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
    gap: 25px;
    text-align: center;
}

.feature {
    background: white;
    padding: 30px 20px;
    border-radius: 10px;
}

.feature span {
    font-size: 35px;
}

.feature h3 {
    color: var(--navy);
    margin: 12px 0;
}

.faq-item {
    max-width: 800px;
    margin: 14px auto;
    padding: 20px;
    background: var(--light);
    border-radius: 7px;
}

.faq-item h3 {
    color: var(--navy);
    font-size: 16px;
}

.faq-item p {
    font-size: 14px;
    margin-top: 8px;
    color: #687586;
}

.contact {
    background: var(--navy);
    color: white;
    text-align: center;
}

.contact h2 {
    color: var(--gold);
    font-size: 32px;
}

.contact p {
    margin-top: 15px;
    color: #dce5ef;
}

.contact-info {
    margin-top: 25px;
}

footer {
    background: #041225;
    color: #cbd5e1;
    text-align: center;
    padding: 30px 8%;
    font-size: 13px;
}

footer strong {
    color: var(--gold);
}

.whatsapp {
    position: fixed;
    right: 22px;
    bottom: 22px;
    background: #20c765;
    color: white;
    padding: 13px 19px;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
    z-index: 100;
    box-shadow: 0 4px 15px #0003;
}

@media(max-width:750px) {
    header {
        justify-content: center;
        text-align: center;
    }

    nav {
        justify-content: center;
        gap: 13px;
    }

    .hero {
        min-height: 520px;
        text-align: center;
        justify-content: center;
    }

    .about {
        grid-template-columns: 1fr;
    }

    section {
        padding: 60px 6%;
    }
}
</style>
</head>

<body>

<header>

    <div class="logo">MI | MALEESHA</div>

    <nav>
        <a href="#home" data-en="Home" data-si="මුල් පිටුව">Home</a>
        <a href="#plans" data-en="Our Plans" data-si="අපගේ සැලසුම්">Our Plans</a>
        <a href="#about" data-en="About" data-si="අපි ගැන">About</a>
        <a href="#contact" data-en="Contact" data-si="අමතන්න">Contact</a>

        <button class="lang-btn" onclick="toggleLanguage()">
            සිංහල
        </button>
    </nav>

</header>

<main>

<div class="hero" id="home">

    <div class="hero-content">

        <div class="hero-label"
        data-en="YOUR FUTURE MATTERS"
        data-si="ඔබේ අනාගතය අපට වැදගත්">
        YOUR FUTURE MATTERS
        </div>

        <h1 data-en="Protect Today. Secure Tomorrow."
        data-si="අද සුරකින්න. හෙට සුරක්ෂිත කරගන්න.">
        Protect Today.<br>Secure Tomorrow.
        </h1>

        <p data-en="Discover insurance and financial protection solutions designed to help you and your family plan for a more secure future."
        data-si="ඔබට සහ ඔබේ පවුලේ අයට වඩාත් සුරක්ෂිත අනාගතයක් සැලසුම් කරගැනීමට උපකාරී වන රක්ෂණ සහ මූල්‍ය ආරක්ෂණ විසඳුම් පිළිබඳ දැනගන්න.">
        Discover insurance and financial protection solutions designed to help you and your family plan for a more secure future.
        </p>

        <a href="#plans" class="btn"
        data-en="Explore Our Plans"
        data-si="අපගේ සැලසුම් බලන්න">
        Explore Our Plans
        </a>

    </div>

</div>

<section class="plans" id="plans">

    <div class="section-heading">

        <h2 data-en="Our Insurance Solutions"
        data-si="අපගේ රක්ෂණ විසඳුම්">
        Our Insurance Solutions
        </h2>

        <div class="gold-line"></div>

        <p data-en="Solutions for every stage of life."
        data-si="ජීවිතයේ සෑම අදියරකටම ගැළපෙන විසඳුම්.">
        Solutions for every stage of life.
        </p>

    </div>

    <div class="card-grid">

        <div class="card">
            <div class="icon">🛡️</div>
            <h3 data-en="Life Protection"
            data-si="ජීවිත රක්ෂණය">Life Protection</h3>
            <p data-en="Explore life insurance options to help protect the financial future of your loved ones."
            data-si="ඔබේ ආදරණීයයන්ගේ මූල්‍ය අනාගතය සුරක්ෂිත කිරීමට ඇති ජීවිත රක්ෂණ විසඳුම් පිළිබඳ දැනගන්න.">
            Explore life insurance options to help protect the financial future of your loved ones.
            </p>
        </div>

        <div class="card">
            <div class="icon">🌅</div>
            <h3 data-en="Retirement Planning"
            data-si="විශ්‍රාම සැලසුම්">Retirement Planning</h3>
            <p data-en="Prepare for your retirement with suitable long-term planning options."
            data-si="සුදුසු දිගුකාලීන සැලසුම් හරහා ඔබේ විශ්‍රාම දිවියට සූදානම් වන්න.">
            Prepare for your retirement with suitable long-term planning options.
            </p>
        </div>

        <div class="card">
            <div class="icon">🎓</div>
            <h3 data-en="Children's Education"
            data-si="දරුවන්ගේ අධ්‍යාපනය">Children's Education</h3>
            <p data-en="Explore education planning options to support your children's future ambitions."
            data-si="ඔබේ දරුවන්ගේ අනාගත අධ්‍යාපනික බලාපොරොත්තු වෙනුවෙන් සැලසුම් සකස් කරගන්න.">
            Explore education planning options to support your children's future ambitions.
            </p>
        </div>

        <div class="card">
            <div class="icon">🏥</div>
            <h3 data-en="Health Protection"
            data-si="සෞඛ්‍ය ආරක්ෂණය">Health Protection</h3>
            <p data-en="Learn about available health protection and medical cover options."
            data-si="ලබාගත හැකි සෞඛ්‍ය ආරක්ෂණ සහ වෛද්‍ය ආවරණ පිළිබඳ දැනගන්න.">
            Learn about available health protection and medical cover options.
            </p>
        </div>

        <div class="card">
            <div class="icon">💰</div>
            <h3 data-en="Savings & Investment"
            data-si="ඉතුරුම් සහ ආයෝජන">Savings & Investment</h3>
            <p data-en="Discover savings and long-term financial planning solutions."
            data-si="ඉතුරුම් සහ දිගුකාලීන මූල්‍ය සැලසුම් විසඳුම් පිළිබඳ දැනගන්න.">
            Discover savings and long-term financial planning solutions.
            </p>
        </div>

    </div>

</section>

<section class="about" id="about">

    <div>

        <h2 data-en="About Maleesha Insurance Advisor"
        data-si="Maleesha Insurance Advisor ගැන">
        About Maleesha Insurance Advisor
        </h2>

        <div class="gold-line" style="margin-left:0"></div>

        <p data-en="Our goal is to help individuals and families understand insurance and financial protection options through clear information and professional guidance. We believe that planning today can help create a more secure tomorrow."
        data-si="පැහැදිලි තොරතුරු සහ වෘත්තීය මාර්ගෝපදේශනය තුළින් පුද්ගලයන්ට සහ පවුල්වලට රක්ෂණ සහ මූල්‍ය ආරක්ෂණ විසඳුම් අවබෝධ කරගැනීමට උපකාර කිරීම අපගේ අරමුණයි. අද කරන සැලසුම් කිරීම හෙට වඩාත් සුරක්ෂිත අනාගතයක් ගොඩනැගීමට උපකාරී වන බව අපි විශ්වාස කරමු.">
        Our goal is to help individuals and families understand insurance and financial protection options through clear information and professional guidance.
        </p>

    </div>

    <div class="about-box">

        <div class="symbol">MI</div>

        <h2 style="color:#d7b45a">
            MALEESHA
        </h2>

        <p data-en="Insurance Advisor"
        data-si="රක්ෂණ උපදේශක">
        Insurance Advisor
        </p>

        <p style="margin-top:15px">
            Your Future, Our Priority.
        </p>

    </div>

</section>

<section class="features">

    <div class="section-heading">

        <h2 data-en="Why Connect With Us?"
        data-si="අප හා සම්බන්ධ වන්නේ ඇයි?">
        Why Connect With Us?
        </h2>

        <div class="gold-line"></div>

    </div>

    <div class="feature-grid">

        <div class="feature">
            <span>🤝</span>
            <h3 data-en="Personal Guidance"
            data-si="පුද්ගලික මාර්ගෝපදේශනය">
            Personal Guidance
            </h3>
            <p data-en="Guidance based on your needs."
            data-si="ඔබේ අවශ්‍යතා අනුව මාර්ගෝපදේශනය.">
            Guidance based on your needs.
            </p>
        </div>

        <div class="feature">
            <span>📚</span>
            <h3 data-en="Clear Information"
            data-si="පැහැදිලි තොරතුරු">
            Clear Information
            </h3>
            <p data-en="Understand available options."
            data-si="ලබාගත හැකි විසඳුම් පිළිබඳ අවබෝධයක්.">
            Understand available options.
            </p>
        </div>

        <div class="feature">
            <span>💬</span>
            <h3 data-en="Customer Support"
            data-si="පාරිභෝගික සහාය">
            Customer Support
            </h3>
            <p data-en="Support when you need information."
            data-si="තොරතුරු අවශ්‍ය විට සහාය ලබාගන්න.">
            Support when you need information.
            </p>
        </div>

    </div>

</section>

<section id="faq">

    <div class="section-heading">

        <h2 data-en="Frequently Asked Questions"
        data-si="නිතර අසන ප්‍රශ්න">
        Frequently Asked Questions
        </h2>

        <div class="gold-line"></div>

    </div>

    <div class="faq-item">
        <h3 data-en="How can I learn about an insurance plan?"
        data-si="රක්ෂණ සැලසුමක් ගැන දැනගන්නේ කොහොමද?">
        How can I learn about an insurance plan?
        </h3>

        <p data-en="Contact us through WhatsApp to request information about available plans."
        data-si="ලබාගත හැකි සැලසුම් පිළිබඳ තොරතුරු ලබාගැනීමට WhatsApp හරහා අප හා සම්බන්ධ වන්න.">
        Contact us through WhatsApp to request information about available plans.
        </p>
    </div>

    <div class="faq-item">
        <h3 data-en="Can I get a personalized quotation?"
        data-si="මට පුද්ගලික මිල ගණන් විස්තරයක් ලබාගත හැකිද?">
        Can I get a personalized quotation?
        </h3>

        <p data-en="You can contact us to discuss your requirements and available options."
        data-si="ඔබේ අවශ්‍යතා සහ ලබාගත හැකි විසඳුම් පිළිබඳ සාකච්ඡා කිරීමට අප හා සම්බන්ධ විය හැකියි.">
        You can contact us to discuss your requirements and available options.
        </p>
    </div>

</section>

<section class="contact" id="contact">

    <h2 data-en="Let's Plan Your Future"
    data-si="ඔබේ අනාගතය සැලසුම් කරමු">
    Let's Plan Your Future
    </h2>

    <p data-en="Have questions? We are ready to help you understand your options."
    data-si="ප්‍රශ්න තිබෙනවාද? ඔබට ඇති විසඳුම් පිළිබඳ අවබෝධයක් ලබාගැනීමට අප සූදානම්.">
    Have questions? We are ready to help you understand your options.
    </p>

    <div class="contact-info">

        <a href="https://wa.me/947XXXXXXXX"
        class="btn"
        target="_blank"
        data-en="Contact on WhatsApp"
        data-si="WhatsApp හරහා අමතන්න">
        Contact on WhatsApp
        </a>

    </div>

</section>

</main>

<footer>

    <p><strong>MALEESHA INSURANCE ADVISOR</strong></p>

    <p>Your Future, Our Priority.</p>

    <br>

    <p>
    This is an independent insurance advisor information website
    and is not the official website of Sri Lanka Insurance.
    </p>

    <p>
    All insurance products are subject to the insurer's
    official policy terms, conditions and eligibility.
    Benefits are not guaranteed unless stated in the policy.
    </p>

    <br>

    <p>© 2026 Maleesha Insurance Advisor. All Rights Reserved.</p>

</footer>

<a href="https://wa.me/947XXXXXXXX"
class="whatsapp"
target="_blank">
💬 WhatsApp
</a>

<script>

let currentLanguage = "en";

function toggleLanguage() {

    currentLanguage =
    currentLanguage === "en" ? "si" : "en";

    document.querySelectorAll("[data-en]").forEach(element => {

        element.textContent =
        element.getAttribute("data-" + currentLanguage);

    });

    document.querySelector(".lang-btn").textContent =
    currentLanguage === "en" ? "සිංහල" : "English";

    document.documentElement.lang = currentLanguage;

}

</script>

</body>
</html>