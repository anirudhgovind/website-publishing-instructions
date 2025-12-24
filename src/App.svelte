<script lang="ts">
  const viteConfig = `import { defineConfig } from 'vite'
import { svelte } from '@sveltejs/vite-plugin-svelte'

export default defineConfig({
  plugins: [svelte()],
  base: '/repository-name/',
  build: {
    outDir: 'docs'
  }
})`;

  const buildInstructions = `build: {
outDir: 'docs'
}`;
</script>

<div class="body">
  <h1>Publishing Svelte Project as a Website</h1>
  <p>
    This website provides instructions on publishing Svelte projects as websites
    using <strong>Github Pages</strong>.
  </p>
  <h2>Pre-requisites</h2>
  <ul>
    <li>
      Make data visualizations/ project that you want to publish as a website.
    </li>
    <ul>
      <li>
        Make sure file sizes are small (max. 100mb each file). (Generally
        speaking, the smaller files are, the better. Although 100mb files are
        technically doable, every person accessing your website will have to
        first download these large websites before they can see it. Depending on
        their internet speeds, this can take a long time. So, we try to keep
        files as small as possible.)
      </li>
    </ul>
    <li>Create a Github account.</li>
    <li>
      Create a Github repo that will be used to host your website. Keep track of
      the name. Avoid spaces and special characters. Use hyphens instead.
    </li>
  </ul>
  <h2>Local Configuration Steps</h2>
  <ol>
    <li>
      Modify <code>vite.config.js</code> as follows:
      <pre><code>
{viteConfig}
    </code></pre>
      <ul>
        <li>
          Be sure to replace <code>repository-name</code> with the name you gave
          your repository.
        </li>
        <li>
          The <code>base</code> argument makes it possible to connect your Github
          repository to the files needed to run the website.
        </li>
        <li>
          <code>{buildInstructions}</code> builds the website and saves the
          output in a folder called <code>docs</code> inside the project's root directory.
        </li>
      </ul>
    </li>
  </ol>
  <h2>Build Steps</h2>
  <ol>
    <li>Build your website using <code>npm run build</code>.</li>
    <li>
      Verify the website built correctly using <code>npm run preview</code>.
    </li>
    <li>Upload files to Github repository.</li>
  </ol>
  <h2>Github Configuration Steps</h2>
  <ol>
    <li>Go to <code>Settings</code> and then, <code>Pages</code>.</li>
    <li>
      Under build and deployment, change
      <code>Branch</code> to <code>main</code>.
    </li>
    <li>Also, change <code>folder</code> to <code>docs</code>.</li>
  </ol>
  <h2>Access Website</h2>
  <ul>
    <li>
      Your website will be accessible at <code
        >https://yourusername.github.io/reposity-name/</code
      >.
    </li>
  </ul>
</div>

<style>
  .body {
    margin: 0 auto;
    max-width: 50em;
  }

  .body {
    font-family: "Helvetica", "Arial", sans-serif;
  }

  .body {
    line-height: 1.5;
    padding: 4em 1em;
  }

  h2 {
    margin-top: 1em;
    padding-top: 1em;
  }

  .body {
    color: #555;
  }

  h1,
  h2,
  strong {
    color: #333;
  }

  code,
  pre {
    background: #eee;
  }

  code {
    padding: 2px 4px;
    vertical-align: text-bottom;
  }

  pre {
    padding: 1em;
  }
</style>
