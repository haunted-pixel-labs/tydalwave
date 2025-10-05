<script>
    import Button from '$lib/components/Button.svelte';
</script>

<!-- Hero Section -->
<section class="hero">
    <div class="hero-content">
        <div class="hero-text">
            <h1>Take Your Data And Leave... Well, After Verifying Everything</h1>
            <p class="hero-subtitle">TydalWave makes comparing and updating data sources effortless. Stop wrestling with spreadsheets and databases—let TydalWave handle the heavy lifting while you focus on what matters.</p>
            <div class="hero-actions">
                <a class="cta-button primary" href="/workflows?new=true">
                    <i class="fa-duotone fa-solid fa-wave"></i>
                    Start Your First Workflow
                </a>
                <a class="cta-button secondary" href="#features">
                    Learn More
                </a>
            </div>
        </div>
        <div class="hero-visual">
            <div class="data-flow-animation">
                <div class="data-source source-1">
                    <i class="fa-duotone fa-solid fa-table"></i>
                    <span>CSV Data</span>
                </div>
                <div class="flow-arrow">
                    <i class="fa-duotone fa-solid fa-arrow-right"></i>
                </div>
                <div class="processor">
                    <i class="fa-duotone fa-solid fa-wave"></i>
                    <span>TydalWave</span>
                </div>
                <div class="flow-arrow">
                    <i class="fa-duotone fa-solid fa-arrow-right"></i>
                </div>
                <div class="data-source source-2">
                    <i class="fa-duotone fa-solid fa-database"></i>
                    <span>Database</span>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- Problems & Solutions Section -->
<section class="problems-solutions" id="features">
    <div class="container">
        <h2>Stop Fighting Your Data</h2>
        <p class="section-subtitle">Data management shouldn't be a battle. TydalWave solves the most common data headaches with elegant workflows.</p>

        <div class="problems-grid">
            <div class="problem-card">
                <div class="problem-icon">
                    <i class="fa-duotone fa-solid fa-exclamation-triangle"></i>
                </div>
                <h3>Manual Data Comparison</h3>
                <p>Tired of manually cross-referencing spreadsheets and databases? TydalWave automatically compares your data sources and highlights discrepancies, saving you hours of tedious work.</p>
            </div>

            <div class="problem-card">
                <div class="problem-icon">
                    <i class="fa-duotone fa-solid fa-arrows-spin"></i>
                </div>
                <h3>Data Synchronization Chaos</h3>
                <p>Keep your data sources in perfect sync. TydalWave creates smart workflows that update multiple systems simultaneously, eliminating the risk of outdated information.</p>
            </div>

            <div class="problem-card">
                <div class="problem-icon">
                    <i class="fa-duotone fa-solid fa-magnifying-glass"></i>
                </div>
                <h3>Verification Bottlenecks</h3>
                <p>Trust but verify. TydalWave provides comprehensive audit trails and verification steps, so you can confidently update critical data knowing every change is tracked and validated.</p>
            </div>
        </div>
    </div>
</section>

<!-- Use Cases Section -->
<section class="use-cases">
    <div class="container">
        <h2>Perfect For These Scenarios</h2>

        <div class="use-case-grid">
            <div class="use-case-card">
                <div class="use-case-header">
                    <i class="fa-duotone fa-solid fa-building"></i>
                    <h3>Customer Database Migration</h3>
                </div>
                <p>Moving from an old CRM to a new system? TydalWave helps you compare customer records, identify duplicates, and ensure no data is lost in the transition.</p>
                <div class="tech-tags">
                    <span class="tag">CRM Migration</span>
                    <span class="tag">Data Deduplication</span>
                    <span class="tag">Record Matching</span>
                </div>
            </div>

            <div class="use-case-card">
                <div class="use-case-header">
                    <i class="fa-duotone fa-solid fa-boxes"></i>
                    <h3>Inventory Reconciliation</h3>
                </div>
                <p>Sync inventory levels across multiple sales channels. TydalWave compares stock levels from your warehouse, e-commerce platform, and retail locations to prevent overselling.</p>
                <div class="tech-tags">
                    <span class="tag">E-commerce</span>
                    <span class="tag">Warehouse Management</span>
                    <span class="tag">Multi-channel Sync</span>
                </div>
            </div>

            <div class="use-case-card">
                <div class="use-case-header">
                    <i class="fa-duotone fa-solid fa-chart-line"></i>
                    <h3>Financial Data Validation</h3>
                </div>
                <p>Ensure financial accuracy by comparing transactions across systems. TydalWave helps accountants verify that their books match bank statements and payment processors.</p>
                <div class="tech-tags">
                    <span class="tag">Accounting</span>
                    <span class="tag">Transaction Matching</span>
                    <span class="tag">Audit Trails</span>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- CTA Section -->
<section class="final-cta">
    <div class="container">
        <h2>Ready to Tame Your Data?</h2>
        <p>Join the wave of professionals who've streamlined their data workflows with TydalWave.</p>
        <a class="cta-button primary large" href="/workflows?new=true">
            <i class="fa-duotone fa-solid fa-wave"></i>
            Create Your First Workflow
        </a>
    </div>
</section>

<style>
    .hero {
        padding: 3rem 1rem;
        background: linear-gradient(135deg, var(--primary-100) 0%, var(--primary-200) 100%);
        border-bottom: 1px solid var(--primary-300);
    }

    .hero-content {
        max-width: 1200px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: 1fr;
        gap: 2rem;
        align-items: center;
    }

    @media (min-width: 768px) {
        .hero-content {
            grid-template-columns: 1.2fr 1fr;
            gap: 4rem;
        }

        .hero {
            padding: 4rem 2rem;
        }
    }

    .hero-text h1 {
        font-size: 2.5rem;
        line-height: 1.2;
        margin-bottom: 1.5rem;
        color: var(--primary-600);
    }

    @media (min-width: 768px) {
        .hero-text h1 {
            font-size: 3.5rem;
        }
    }

    .hero-subtitle {
        font-size: 1.2rem;
        line-height: 1.6;
        margin-bottom: 2rem;
        color: var(--neutral-800);
    }

    .hero-actions {
        display: flex;
        flex-direction: column;
        gap: 1rem;
    }

    @media (min-width: 768px) {
        .hero-actions {
            flex-direction: row;
            gap: 1.5rem;
        }
    }

    .cta-button {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 0.5rem;
        padding: 1rem 2rem;
        border-radius: 0.5rem;
        text-decoration: none;
        font-family: var(--header-font);
        font-size: 1.1rem;
        font-weight: 500;
        transition: all 0.3s ease;
        border: 2px solid transparent;
        min-width: fit-content;
    }

    .cta-button.primary {
        background: var(--primary-500);
        color: var(--neutral-900);
        border-color: var(--primary-500);
    }

    .cta-button.primary:hover {
        background: var(--primary-600);
        border-color: var(--primary-600);
        box-shadow: 0 0 2rem var(--primary-500);
        transform: translateY(-2px);
    }

    .cta-button.secondary {
        background: transparent;
        color: var(--primary-500);
        border-color: var(--primary-500);
    }

    .cta-button.secondary:hover {
        background: var(--primary-500);
        color: var(--neutral-900);
    }

    .cta-button.large {
        padding: 1.25rem 2.5rem;
        font-size: 1.3rem;
    }

    .data-flow-animation {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 1rem;
        padding: 2rem;
        background: var(--neutral-100);
        border-radius: 1rem;
        border: 1px solid var(--primary-300);
    }

    @media (min-width: 768px) {
        .data-flow-animation {
            flex-direction: row;
            justify-content: space-between;
        }
    }

    .data-source, .processor {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0.5rem;
        padding: 1rem;
        background: var(--primary-200);
        border-radius: 0.5rem;
        border: 1px solid var(--primary-400);
        min-width: 100px;
    }

    .processor {
        background: var(--primary-500);
        color: var(--neutral-900);
        font-weight: bold;
    }

    .data-source i, .processor i {
        font-size: 2rem;
        color: var(--primary-600);
    }

    .processor i {
        color: var(--neutral-900);
    }

    .flow-arrow {
        color: var(--primary-500);
        font-size: 1.5rem;
        transform: rotate(90deg);
    }

    @media (min-width: 768px) {
        .flow-arrow {
            transform: rotate(0deg);
        }
    }

    .problems-solutions {
        padding: 4rem 1rem;
        background: var(--neutral-50);
    }

    .container {
        max-width: 1200px;
        margin: 0 auto;
    }

    .problems-solutions h2, .use-cases h2, .final-cta h2 {
        text-align: center;
        font-size: 2.5rem;
        margin-bottom: 1rem;
        color: var(--primary-600);
    }

    .section-subtitle {
        text-align: center;
        font-size: 1.1rem;
        margin-bottom: 3rem;
        color: var(--neutral-700);
        max-width: 600px;
        margin-left: auto;
        margin-right: auto;
    }

    .problems-grid, .use-case-grid {
        display: grid;
        grid-template-columns: 1fr;
        gap: 2rem;
        margin-top: 3rem;
    }

    @media (min-width: 768px) {
        .problems-grid {
            grid-template-columns: repeat(3, 1fr);
        }

        .use-case-grid {
            grid-template-columns: repeat(3, 1fr);
        }
    }

    .problem-card, .use-case-card {
        background: var(--neutral-100);
        padding: 2rem;
        border-radius: 1rem;
        border: 1px solid var(--primary-200);
        text-align: center;
        transition: transform 0.3s ease, box-shadow 0.3s ease;
    }

    .problem-card:hover, .use-case-card:hover {
        transform: translateY(-5px);
        box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    }

    .problem-icon {
        font-size: 3rem;
        color: var(--primary-500);
        margin-bottom: 1rem;
    }

    .problem-card h3, .use-case-card h3 {
        font-size: 1.5rem;
        margin-bottom: 1rem;
        color: var(--primary-600);
    }

    .use-cases {
        padding: 4rem 1rem;
        background: var(--primary-100);
    }

    .use-case-header {
        display: flex;
        align-items: center;
        gap: 1rem;
        margin-bottom: 1rem;
    }

    .use-case-header i {
        font-size: 2rem;
        color: var(--primary-500);
    }

    .tech-tags {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
        margin-top: 1rem;
        justify-content: center;
    }

    .tag {
        background: var(--primary-300);
        color: var(--neutral-900);
        padding: 0.25rem 0.75rem;
        border-radius: 1rem;
        font-size: 0.8rem;
        font-weight: 500;
    }

    .final-cta {
        padding: 4rem 1rem;
        background: var(--primary-200);
        text-align: center;
    }

    .final-cta p {
        font-size: 1.1rem;
        margin-bottom: 2rem;
        color: var(--neutral-800);
    }

    @media (max-width: 767px) {
        .hero-text h1 {
            font-size: 2rem;
        }

        .problems-solutions h2, .use-cases h2, .final-cta h2 {
            font-size: 2rem;
        }

        .problems-solutions, .use-cases, .final-cta {
            padding: 2rem 1rem;
        }
    }
</style>