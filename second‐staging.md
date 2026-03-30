<html><head></head><body><h1>Deploying to staging-v2</h1>
<h2>Overview</h2>
<p><code>staging-v2</code> is a second full-stack staging environment running in parallel with <code>staging</code> on the same GKE cluster. It has its own namespace, services, and subdomains — changes there do not affect <code>staging</code>.</p>

Environment | Branch | Subdomain pattern | Namespace
-- | -- | -- | --
staging | stage | <service>.edgecomenergy.net | staging
staging-v2 | stage-v2 | <service>.v2.edgecomenergy.net | staging-v2

| URL                                           | Service        | CI workflow ready |
|-----------------------------------------------|----------------|:-----------------:|
| https://admin.v2.edgecomenergy.net            | admin          | ✅                |
| https://alberta.v2.edgecomenergy.net          | alberta        | ⬜                |
| https://analyzer.v2.edgecomenergy.net         | analyzer       | ⬜                |
| https://api.v2.edgecomenergy.net              | core           | ✅                |
| https://btrack.v2.edgecomenergy.net           | btrack         | ✅                |
| https://copilot.v2.edgecomenergy.net          | copilot        | ⬜                |
| https://core.v2.edgecomenergy.net             | core (gRPC)    | ✅                |
| https://demo.v2.edgecomenergy.net             | portal         | ✅                |
| https://drms.v2.edgecomenergy.net             | core           | ✅                |
| https://edi.v2.edgecomenergy.net              | edi            | ⬜                |
| https://ieso.v2.edgecomenergy.net             | ptrack         | ✅                |
| https://north-stone.v2.edgecomenergy.net      | north-stone    | ⬜                |
| https://notif-center.v2.edgecomenergy.net     | notif-center   | ⬜                |
| https://notification.v2.edgecomenergy.net     | notification   | ⬜                |
| https://peak-perf.v2.edgecomenergy.net        | peak-perf      | ⬜                |
| https://portal.v2.edgecomenergy.net           | portal         | ✅                |
| https://ptrack.v2.edgecomenergy.net           | ptrack         | ✅                |
| https://report.v2.edgecomenergy.net           | reports-portal | ✅                |
| https://weather.v2.edgecomenergy.net          | weather        | ⬜                |


<h2>How to deploy</h2>
<p>Push your branch to <code>stage-v2</code> in your service repo:</p>
<pre><code class="language-bash">git checkout -b stage-v2
git push origin stage-v2
</code></pre>
<p>The GitHub Actions workflow (<code>.github/workflows/release-staging-v2.yml</code>) will:</p>
<ol>
<li>Build a Docker image tagged <code>v2-&lt;git-sha&gt;</code></li>
<li>Push it to Artifact Registry</li>
<li>Deploy to the <code>staging-v2</code> namespace via <code>kubectl set image</code></li>
</ol>
<h2>Image tagging</h2>
<p>Each <code>stage-v2</code> push produces a uniquely tagged image: <code>&lt;service&gt;:v2-&lt;sha&gt;</code>. This is separate from the <code>latest</code> tag used by <code>staging</code>, so the two environments never share or clobber each other's images.</p>
<h2>Keeping stage-v2 up to date</h2>
<p><code>stage-v2</code> does not auto-sync from <code>stage</code>. You manage it manually:</p>
<pre><code class="language-bash"># Bring stage-v2 up to date with stage
git checkout stage-v2
git merge stage
git push origin stage-v2
</code></pre>
<p>Or rebase if you prefer a clean history:</p>
<pre><code class="language-bash">git rebase stage
git push origin stage-v2 --force-with-lease
</code></pre>
<h2>URLs</h2>
<p>All <code>staging-v2</code> services are available at <code>*.v2.edgecomenergy.net</code>. For example:</p>
<ul>
<li>Portal → https://portal.v2.edgecomenergy.net</li>
<li>API → https://api.v2.edgecomenergy.net</li>
<li>pTrack → https://ptrack.v2.edgecomenergy.net</li>
</ul>