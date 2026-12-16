---
layout: default
title: Robin's Portfolio
description: AI Medical Imaging & 3D Data Processing Specialist
---

<div class="intro-container">
    <div class="intro-copy">
        <p class="intro-kicker">Universidad de Holguín · Faculty of Engineering</p>
        <h1><span class="hello">Hello, I'm</span><em>Robin.</em></h1>
        <p class="intro-role">AI Medical Imaging · 3D Data Processing · Neuroscience Research</p>
        <p>
            I am a researcher and full-stack developer committed to leveraging artificial intelligence to <strong>advance healthcare and brain research</strong>.
            My work bridges the gap between deep learning and clinical application, specializing in brain MRI processing, 3D visualization, and automated disease detection.
        </p>
    </div>
    <figure class="hero-figure">
        <div class="hero-frame">
            <img src="{{ '/assets/images/hero-banner.png' | relative_url }}" alt="Sagittal rendering of a human brain, with the brainstem and the branching cerebellum" width="1088" height="608" fetchpriority="high">
        </div>
        <figcaption><span>Fig. 01</span> Sagittal plate</figcaption>
    </figure>
</div>

<section id="highlights" class="highlights">
    <div class="highlight-card">
        <div class="highlight-num">01</div>
        <div class="highlight-label">National Award 2024</div>
        <p>Annual National Award of the Cuban Academy of Sciences (conferred 2025) for pioneering the use of deep learning to quantify brain structure reduction in SCA2.</p>
    </div>
    <div class="highlight-card">
        <div class="highlight-num">02</div>
        <div class="highlight-label">Associate Researcher</div>
        <p>Scientific Degree of Associate Researcher, Universidad de Ciencias Médicas Holguín (2026).</p>
    </div>
    <div class="highlight-card">
        <div class="highlight-num">03</div>
        <div class="highlight-label">Peer Reviewer</div>
        <p>BMC Medical Imaging (2025), Neural Computing and Applications (2023–2026), The Cerebellum (2023).</p>
    </div>
    <div class="highlight-card">
        <div class="highlight-num">04</div>
        <div class="highlight-label">Full Professor &amp; Director</div>
        <p>Faculty of Engineering, Universidad de Holguín (2015-present), and Director of the Centre for CADCAM Studies (2023–present).</p>
    </div>
</section>

<section id="specializations">
    <p class="section-index">01 · Practice</p>
    <h2>Core Specializations</h2>
    <div class="skills-grid">
        <div class="skill-category">
            <h3><span class="skill-index">01</span>Medical Imaging &amp; AI</h3>
            <ul class="skill-list">
                <li>Brain MRI Processing &amp; Segmentation</li>
                <li>3D Convolutional Neural Networks (3D CNN)</li>
                <li>Disease Detection (Ataxia, Neurodegeneration)</li>
                <li>Clinical Image Analysis Pipelines</li>
            </ul>
        </div>
        <div class="skill-category">
            <h3><span class="skill-index">02</span>3D Data Processing</h3>
            <ul class="skill-list">
                <li>Point Cloud Processing &amp; Analysis</li>
                <li>Mesh Processing</li>
                <li>Volumetric Rendering &amp; Visualization</li>
            </ul>
        </div>
        <div class="skill-category">
            <h3><span class="skill-index">03</span>Development Stack</h3>
            <ul class="skill-list">
                <li><strong>Python</strong> PyTorch, TensorFlow/Keras, NumPy, SciPy</li>
                <li><strong>Medical</strong> NiBabel, ANTsPy, PyROBEX</li>
                <li><strong>Tools</strong> Docker, Git, Linux/Bash</li>
                <li><strong>Languages</strong> Python, C++, Java, Rust (Learning)</li>
            </ul>
        </div>
    </div>
</section>

<section id="projects">
    <p class="section-index">02 · Selected work</p>
    <h2>Featured Projects</h2>

    <div class="project-list">

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/mipaim-unet.png' | relative_url }}" alt="Brain MRI slice with red and green segmentation overlay" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/mipaim_unet">MIPAIM-UNET</a></span>
            </div>
            <p>Advanced 3D UNet architectures designed for precise <strong>brain MRI segmentation</strong> tailored for clinical research applications.</p>
            <div class="project-tech">Python / TensorFlow / Keras / 3D CNN</div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/qcnn.png' | relative_url }}" alt="Standard and quaternion-processed brain MRI slices side by side" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/cnn_vs_qcnn_medical_imaging">CNN vs. QCNN Medical Imaging</a></span>
            </div>
            <p>A comparative study and implementation of traditional UNet versus <strong>Quaternion-based UNet</strong> for enhanced medical image segmentation performance.</p>
            <div class="project-tech">Python / TensorFlow / QCNN / Research</div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/neuro-code-utils.png' | relative_url }}" alt="3D brain mesh with highlighted subcortical regions" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/neuro_code_utils">Neuro Code Utils</a></span>
            </div>
            <p>A comprehensive toolkit for neuroscience deep learning, featuring utilities for image preprocessing, model conversion, and statistical analysis.</p>
            <div class="project-tech">PyTorch / ANTsPy / ONNX / TensorFlow</div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/mri-viewer.png' | relative_url }}" alt="3D MRI volume viewer interface with slice planes" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/advanced-3d-mri-viewer">Advanced 3D MRI Viewer</a></span>
            </div>
            <p>Interactive desktop application for 3D visualization of MRI data, supporting real-time rendering and segmentation overlays.</p>
            <div class="project-tech">Python / PyQt5 / VTK / NiBabel</div>
        </div>

        <div class="project-card project-card--lead" id="neuroscan-ai">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/neuroscan-ai.png' | relative_url }}" alt="NeuroScan AI window with axial, coronal, and sagittal MRI planes and a 3D segmentation surface" width="1361" height="736" loading="lazy">
            </div>
            <div class="project-body">
                <div class="project-header">
                    <span class="project-title"><a href="https://github.com/robbinc91/neuroscan-ai">NeuroScan AI</a></span>
                </div>
                <p>Desktop application for advanced MRI analysis. It opens NIfTI and DICOM volumes, with orthogonal and 3D views, local processing, and segmentation.</p>
                <div class="project-tech">Electron / React / TypeScript</div>
            </div>
        </div>

        <div class="project-card project-card--lead" id="renewable-energy">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/energy.png' | relative_url }}" alt="Technical plate with a sun, a three-blade rotor, and a row of generation bars" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-body">
                <div class="project-header">
                    <span class="project-title">Management of Renewable Energy Sources</span>
                    <a class="project-btn" href="https://future-energy-management.netlify.app/" target="_blank" rel="noopener noreferrer">Live preview</a>
                </div>
                <p class="live-pip">Live</p>
                <p>A live application for the management of renewable energy sources. The repository is private.</p>
                <p class="project-note">Free ngrok tunnel. Click <strong>Access</strong> on the warning page to enter the app.</p>
                <div class="project-tech">Private repository · Live preview</div>
            </div>
        </div>

        <div class="project-card project-card--lead" id="scivirtual">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/scivirtual.png' | relative_url }}" alt="Technical plate with a congress seal and a session program" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-body">
                <div class="project-header">
                    <span class="project-title">SciVirtual</span>
                    <a class="project-btn" href="https://scivirtual.com/" target="_blank" rel="noopener noreferrer">Live site</a>
                </div>
                <p class="live-pip">Live</p>
                <p>A host for scientific events. Deferred virtual congresses, courses, and conferences stay open for weeks, with registration, submissions, and certificates.</p>
                <p class="project-note">Developer, maintainer, and admin. The repository is private.</p>
                <div class="project-tech">Private repository · Live site</div>
            </div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/cecadcam.png' | relative_url }}" alt="CNC machining center in an engineering workshop" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/cecadcam-info">CE CAD/CAM Info</a></span>
                <a href="https://cecadcam-uho.netlify.app/" target="_blank" rel="noopener noreferrer" class="project-btn">Live Preview</a>
            </div>
            <p>Informational website for the Suty Center CAD/CAM at the University of Holguín.</p>
            <div class="project-tech">HTML5 / CSS3 / JavaScript</div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/coj.png' | relative_url }}" alt="Terminal showing an accepted competitive programming solution" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/coj-solutions">COJ solutions</a></span>
            </div>
            <p>My accepted solutions for the competitive programming problems from the Caribbean Online Judge (COJ).</p>
            <div class="project-tech">C++ / C / Python / Java</div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/nlp.png' | relative_url }}" alt="Document text with colored word segmentation highlights" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/himm-crf-nlp-text-segmentation">CRF and HMM for NLP</a></span>
            </div>
            <p>A very old implementation of Hidden Markov Models (HMM) and Conditional Random Fields (CRF) for multilingual text segmentation.</p>
            <div class="project-tech">NLP / HMM / CRF / Python / NumPy</div>
        </div>

        <div class="project-card">
            <div class="project-media">
                <img class="project-card-img" src="{{ '/assets/images/rust.png' | relative_url }}" alt="Terminal displaying Rust source code" width="1088" height="608" loading="lazy">
            </div>
            <div class="project-header">
                <span class="project-title"><a href="https://github.com/robbinc91/sololearn-rust">Rust learning journey</a></span>
            </div>
            <p>Rust Learning Journey.</p>
            <div class="project-tech">Rust / Learning</div>
        </div>

    </div>

    <p class="more-projects"><a href="https://github.com/robbinc91?tab=repositories">View all projects on GitHub →</a></p>
</section>

<section id="publications">
    <p class="section-index">03 · Record</p>
    <h2>Selected Publications</h2>

    <div class="pub-item">
        <div class="pub-year">2025</div>
        <div>
            <div class="pub-title">Deep Learning-Based Assessment of Brainstem Volume Changes in Spinocerebellar Ataxia Type 2 (SCA2): A Study on Patients and Preclinical Subjects</div>
            <div class="pub-journal">Sensors, 25(19), 6009 (2025)</div>
            <a class="pub-doi" href="https://doi.org/10.3390/s25196009">DOI 10.3390/s25196009</a>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2024</div>
        <div>
            <div class="pub-title">Automated Thalamic Nuclei Segmentation from Brain T1-W MRI Using Convolutional Neural Networks</div>
            <div class="pub-journal">A Cross-Disciplinary Exploration of STEM. STEMEPS 2024. Springer Proceedings in Materials, vol 85. Springer, Cham (2024)</div>
            <a class="pub-doi" href="https://doi.org/10.1007/978-3-031-99987-1_43">DOI 10.1007/978-3-031-99987-1_43</a>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2023</div>
        <div>
            <div class="pub-title">ConvNets for automatic detection of polyglutamine SCAs from brain MRIs: state of the art applications</div>
            <div class="pub-journal">Med Biol Eng Comput 61, 1–24 (2023)</div>
            <a class="pub-doi" href="https://doi.org/10.1007/s11517-022-02714-w">DOI 10.1007/s11517-022-02714-w</a>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2022</div>
        <div>
            <div class="pub-title">Convolutional Neural Networks for Segmenting Cerebellar Fissures from Magnetic Resonance Imaging</div>
            <div class="pub-journal">Sensors, 22(4), 1345 (2022)</div>
            <a class="pub-doi" href="https://doi.org/10.3390/s22041345">DOI 10.3390/s22041345</a>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2021</div>
        <div>
            <div class="pub-title">Convolutional Neural Networks as Support Tools for Spinocerebellar Ataxia Detection from Magnetic Resonances</div>
            <div class="pub-journal">Progress in Artificial Intelligence and Pattern Recognition. IWAIPR 2021. Lecture Notes in Computer Science, vol 13055. Springer, Cham (2021)</div>
            <a class="pub-doi" href="https://doi.org/10.1007/978-3-030-89691-1_11">DOI 10.1007/978-3-030-89691-1_11</a>
        </div>
    </div>

</section>

<section id="talks">
    <div class="section-head">
        <div>
            <p class="section-index">04 · Talks</p>
            <h2>Presentations</h2>
        </div>
        <a class="project-btn" href="{{ '/assets/pdf/cv.pdf' | relative_url }}" download>Download CV (PDF)</a>
    </div>

    <div class="pub-item">
        <div class="pub-year">2025</div>
        <div>
            <div class="pub-title">Brainstem Segmentation in 3D MRI using Quaternion-Valued CNNs</div>
            <div class="pub-journal">XII Jornadas de I+D+i, Seville, Spain (Oct 2025)</div>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2025</div>
        <div>
            <div class="pub-title">AI tools for MRI segmentation</div>
            <div class="pub-journal">Exociencia Holguín, Cuba (May 2025)</div>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2023</div>
        <div>
            <div class="pub-title">Comparing thalamic volumetry in a Cuban SCA2 cohort using atlas-based segmentation</div>
            <div class="pub-journal">X Jornada de Investigación, Desarrollo e Innovación, Seville, Spain (Oct 2023)</div>
        </div>
    </div>

    <div class="pub-item">
        <div class="pub-year">2021</div>
        <div>
            <div class="pub-title">Automating SCAs characterization: ConvNets for human cerebellum segmentation</div>
            <div class="pub-journal">X Convención Científica Internacional, Matanzas, Cuba (Apr 2021)</div>
        </div>
    </div>
</section>

<section id="contact">
    <div class="contact-layout">
        <div>
            <p class="section-index">05 · Correspondence</p>
            <h2>Connect</h2>
            <p class="contact-lead">Open to collaborations in medical AI, neuroimaging research, and 3D data analysis.</p>
        </div>
        <div class="contact-links">
            <a class="contact-btn" href="mailto:robbinc91@gmail.com">
                <span>
                    <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M24 5.457v13.909c0 .904-.732 1.636-1.636 1.636h-3.819V11.73L12 16.64l-6.545-4.91v9.273H1.636A1.636 1.636 0 0 1 0 19.366V5.457c0-2.023 2.309-3.178 3.927-1.964L5.455 4.64 12 9.548l6.545-4.91 1.528-1.145C21.69 2.28 24 3.434 24 5.457z"/></svg>
                    Email
                </span>
            </a>
            <a class="contact-btn" href="https://github.com/robbinc91">
                <span>
                    <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
                    GitHub
                </span>
            </a>
            <a class="contact-btn" href="https://linkedin.com/in/robin-cabeza-ruiz-50575b113/">
                <span>
                    <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
                    LinkedIn
                </span>
            </a>
            <a class="contact-btn" href="https://scholar.google.com/citations?user=MAtFl38AAAAJ&hl">
                <span>
                    <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M5.242 13.769L0 9.5 12 0l12 9.5-5.242 4.269C17.548 11.249 14.978 9.5 12 9.5c-2.977 0-5.548 1.748-6.758 4.269zM12 10a7 7 0 1 0 0 14 7 7 0 0 0 0-14z"/></svg>
                    Google Scholar
                </span>
            </a>
        </div>
    </div>
</section>
