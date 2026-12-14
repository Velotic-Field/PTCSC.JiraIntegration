# PTCSC.JiraIntegration

This ThingWorx building block connects to Jira, lists projects and issues, and demonstrates how to create, update, and delete issues. The demo also shows how to map Jira custom fields into a ThingWorx InfoTable and mashup.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.JiraIntegration/releases/tag/v1.0.0) · [User manual](https://github.com/Velotic-Field/PTCSC.JiraIntegration/releases/download/v1.0.0/PTCSC.JiraIntegration_UserManual.docx)

## Requirements

The manual documents ThingWorx 9.3.7 and PTC Common Building Blocks and Solution Framework 1.2.0. The sample uses Jira REST API v2 and v3 calls. Use a Jira account with access to your test project.

## Install and try the demo

1. Install the PTC base building blocks, then import `PTCSC.JiraIntegration.xml` using ThingWorx Composer.
2. On `PTCSC.JiraIntegration.Manager`, open the **Configuration** table and set the Jira server URL, username, and API credential.
3. Open `PTCSC.JiraIntegration.Main_MU`. Select a project and refresh to list its issues.
4. Before trying issue creation or editing, review the custom-field IDs used by the demo and update them for your Jira instance. Use a test project for write operations.

## Adapt the custom fields

Use `QueryProjectTasks` to see the issue JSON and identify the IDs Jira assigned to your project's custom fields. Update `ParseProjectInfo` on `PTCSC.JiraIntegration.Management_TS` and keep `PTCSC.JiraIntegration.TicketInfo_DS` and the mashup bindings in sync. The manual walks through the sample start date, end date, and type fields.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
