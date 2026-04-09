<html><body>
<!--StartFragment--><html><head></head><body><h1>CI/CD</h1>
<h2>Overview</h2>
<p>The project uses <strong>GitHub Actions</strong> for continuous integration and continuous delivery. Two separate pipelines run for the backend and frontend, each triggered independently based on which files changed. This ensures that a frontend-only change does not waste time running backend tests, and vice versa.</p>
<p>CI/CD serves three purposes in this project: it catches broken code before it reaches shared branches, it enforces code quality standards (compilation, linting, tests) automatically, and it provides confidence that every pull request into <code>dev</code> or <code>main</code> is verified by an independent environment — not just the developer's local machine.</p>
<hr>
<h2>Pipeline Triggers</h2>
<p>Both pipelines share the same trigger configuration:</p>

Event | Branches | Condition
-- | -- | --
push | main | Always runs when code is pushed to main
pull_request | main, dev | Runs when a PR targets main or dev, but only if files in the relevant directory changed


<p>The <code>paths</code> filter is the key optimization. The backend pipeline only triggers when files under <code>backend/**</code> change, and the frontend pipeline only triggers when files under <code>frontend/**</code> change. This prevents unnecessary pipeline runs and saves CI minutes.</p>
<hr>
<h2>Backend Pipeline — <code>backend-ci.yml</code></h2>
<p>Runs on <code>ubuntu-latest</code> with JDK 21 (Temurin distribution), matching the project's Java version requirement.</p>
<h3>Steps</h3>
<p><strong>Checkout</strong> — Pulls the repository code that triggered the workflow using <code>actions/checkout@v4</code>.</p>
<p><strong>JDK Setup</strong> — Installs JDK 21 via <code>actions/setup-java@v4</code>. The Temurin distribution is used as it is the standard open-source OpenJDK build.</p>
<p><strong>Maven Cache</strong> — Caches the <code>~/.m2/repository</code> directory using a hash of <code>pom.xml</code> as the cache key. If <code>pom.xml</code> hasn't changed between runs, Maven skips downloading all dependencies and uses the cache instead. This significantly speeds up subsequent pipeline runs.</p>
<p><strong>Build and Test</strong> — Runs <code>mvn clean install --batch-mode</code> from the <code>backend</code> directory. This single command performs three things in sequence: cleans any previous build artifacts, compiles the source code, and runs all unit tests. The <code>--batch-mode</code> flag suppresses interactive prompts and download progress output, keeping CI logs clean. If any test fails, the pipeline fails and the PR is blocked from merging.</p>
<hr>
<h2>Frontend Pipeline — <code>frontend-ci.yml</code></h2>
<p>Runs on <code>ubuntu-latest</code> with Node.js 20.x, using npm for dependency management.</p>
<h3>Steps</h3>
<p><strong>Checkout</strong> — Same as the backend pipeline.</p>
<p><strong>Node.js Setup</strong> — Installs Node.js 20.x via <code>actions/setup-node@v4</code> with npm caching enabled. The cache key is derived from <code>frontend/package-lock.json</code>, so dependencies are only re-downloaded when the lockfile changes.</p>
<p><strong>Install Dependencies</strong> — Runs <code>npm ci</code> instead of <code>npm install</code>. The difference is important: <code>npm ci</code> installs exactly what is specified in <code>package-lock.json</code> without modifying it, ensuring reproducible builds across all environments. <code>npm install</code> can update the lockfile, which introduces inconsistency.</p>
<p><strong>Lint</strong> — Runs <code>npm run lint</code> to enforce code style and catch common errors (unused variables, missing imports, formatting violations). This acts as an automated code review for stylistic consistency.</p>
<p><strong>Build</strong> — Runs <code>npm run build</code> to compile the Vue application for production. This catches template errors, TypeScript issues, and import problems that might not surface during development with hot-reload.</p>
<p><strong>Test</strong> — Runs <code>npm run test:unit</code> to execute frontend unit tests. The pipeline passes if no tests are found, allowing the team to add tests incrementally without blocking CI.</p>
<hr>
<h2>How CI/CD Fits the Development Workflow</h2>
<p>The pipelines integrate directly with the team's Git workflow:</p>
<ol>
<li>Developer works on an issue branch</li>
<li>Developer pulls <code>dev</code> into their branch and resolves conflicts locally</li>
<li>Developer runs tests locally (<code>mvn test</code> / <code>npm run test:unit</code>)</li>
<li>Developer pushes and creates a PR into <code>dev</code></li>
<li>GitHub Actions automatically runs the relevant pipeline</li>
<li>If the pipeline fails, the PR is blocked — the developer must fix the issue before merging</li>
<li>If the pipeline passes, the team reviews and merges the PR</li>
</ol>
<p>This ensures that <code>dev</code> and <code>main</code> always contain code that compiles, passes linting, and passes all tests. No broken code reaches shared branches regardless of whether a developer forgot to run tests locally.</p>
<hr>
<h2>Why This Matters for the Project</h2>
<p>The KravSpec requires CI/CD usage during development (requirement 4.5). Beyond satisfying the requirement, the pipelines provide practical value:</p>
<p><strong>Early failure detection</strong> — A missing import, a broken test, or a linting violation is caught within minutes of pushing, not days later when another team member pulls the broken code.</p>
<p><strong>Consistent environments</strong> — Tests run on a clean Ubuntu instance with no local configuration. If it passes in CI, it works everywhere.</p>
<p><strong>Path-based filtering</strong> — Frontend and backend are independent modules. Triggering pipelines only for changed paths respects this separation and avoids wasting CI resources.</p>
<p><strong>Dependency caching</strong> — Both Maven and npm dependencies are cached between runs, reducing pipeline execution time from minutes to seconds for unchanged dependency trees.</p></body></html><!--EndFragment-->
</body>
</html>

