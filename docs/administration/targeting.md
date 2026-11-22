---
layout: default
title: Workload targeting
parent: Runner
nav_order: 7
permalink: /axio/administration/runner/targeting/
---



<link rel="stylesheet" href="{{ '/assets/css/workload-targeting.css' | relative_url }}">



<div class="workload-targeting-doc">

  <h1>Workload targeting</h1>

  <p class="lead">
    Stacks, deployments, and workflow templates define how work is assigned
    to a runner. The Runners page is used to register and organize agents,
    while targeting is configured on the workload.
  </p>

  <section class="doc-panel strategies-panel">

    <div class="section-heading">
      <span class="section-icon green">◎</span>
      <h2>Targeting strategies</h2>
    </div>

    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>Strategy</th>
            <th>What you set</th>
            <th>Behavior</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><code>automatic</code></td>
            <td>Nothing required</td>
            <td>Best available self-hosted runner within the applicable scope</td>
          </tr>
          <tr>
            <td><code>runner-group</code></td>
            <td>Group name</td>
            <td>Only runners in that group that are online, in scope, and have capacity</td>
          </tr>
          <tr>
            <td><code>specific-runner</code></td>
            <td>Runner name</td>
            <td>Use one specific agent</td>
          </tr>
          <tr>
            <td><code>labels</code></td>
            <td>Customer labels</td>
            <td>All listed labels must match the runner's labels</td>
          </tr>
        </tbody>
      </table>
    </div>

  </section>

  <div class="two-column">

    <section class="doc-panel">

      <div class="section-heading">
        <span class="section-icon blue">⚙</span>
        <h2>Runner selection</h2>
      </div>

      <p>
        Choose how a workload identifies the runner it needs.
      </p>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Selection</th>
              <th>Behavior</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><code>automatic</code></td>
              <td>Uses the best available eligible runner.</td>
            </tr>
            <tr>
              <td><code>runner-group</code></td>
              <td>Restricts selection to a specified runner group.</td>
            </tr>
            <tr>
              <td><code>specific-runner</code></td>
              <td>Targets a particular registered runner.</td>
            </tr>
            <tr>
              <td><code>labels</code></td>
              <td>Matches runners using the required labels.</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div class="callout info">
        <span class="callout-icon">i</span>
        <p>
          All selection options are subject to runner availability,
          group scope, labels, and capacity.
        </p>
      </div>

    </section>

    <section class="doc-panel">

      <div class="section-heading">
        <span class="section-icon green">⌘</span>
        <h2>Scope chain</h2>
      </div>

      <p>
        Runner eligibility is determined by the workload's scope:
        <strong>environment → project → organization</strong>.
        Only runners whose group scope covers that resource are considered.
      </p>

      <div class="scope-chain">

        <div class="scope-item environment">
          <span class="scope-icon">◆</span>
          <div>
            <strong>Environment</strong>
            <span>Runners in groups scoped to this environment</span>
          </div>
        </div>

        <div class="scope-arrow">↓</div>

        <div class="scope-item project">
          <span class="scope-icon">■</span>
          <div>
            <strong>Project</strong>
            <span>Runners in groups scoped to this project</span>
          </div>
        </div>

        <div class="scope-arrow">↓</div>

        <div class="scope-item organization">
          <span class="scope-icon">▦</span>
          <div>
            <strong>Organization</strong>
            <span>Runners in groups scoped to this organization</span>
          </div>
        </div>

      </div>

      <div class="callout info">
        <span class="callout-icon">i</span>
        <p>
          A workspace-scoped group is not used by another workspace.
          An organization-scoped group is eligible throughout the organization,
          subject to labels and capacity.
        </p>
      </div>

    </section>

  </div>

  <div class="two-column bottom-grid">

    <section class="doc-panel eligibility-panel">

      <div class="section-heading">
        <span class="section-icon pink">✓</span>
        <h2>Eligibility checklist</h2>
      </div>

      <p>A runner can take a job only if all of these are true:</p>

      <ol class="checklist">
        <li>Effective status is <code>ONLINE</code> (heartbeat ≤ 90 seconds)</li>
        <li>Not paused, draining, disabled, or in maintenance</li>
        <li>Has a free job slot <code>activeJobs &lt; maxConcurrentJobs</code></li>
        <li>Labels match</li>
        <li>Group scope covers the workload</li>
        <li>Version is not <code>BLOCKED</code></li>
      </ol>

    </section>

    <div class="right-stack">

      <section class="doc-panel no-match-panel">

        <div class="section-heading">
          <span class="section-icon orange">!</span>
          <h2>When no runner matches</h2>
        </div>

        <p>Deployment and workflow logs may show:</p>

        <div class="error-box">
          <ul>
            <li><code>No runner is available</code></li>
            <li>Required labels do not match any available runner</li>
            <li>No runner has available job capacity</li>
            <li>IaC CLI missing on the assigned runner</li>
          </ul>
        </div>

      </section>

    </div>

  </div>

</div>



<nav class="page-navigation cost-page-navigation" aria-label="Documentation navigation">

    <a class="nav-button previous"
       href="{{ '/axio/administration/runner/labels/' | relative_url }}">
       ← Labels
    </a>

    <a class="nav-button next"
       href="{{ '/axio/administration/runner/lifecycle/' | relative_url }}">
       Status and lifecycle →
    </a>

  </nav>
