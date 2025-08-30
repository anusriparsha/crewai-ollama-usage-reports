# crewai-ollama-usage-reports

A simple multi-agent system built with CrewAI and Ollama to analyze YAML utilization data and generate two Markdown reports: one for utilization analysis and another for authentication test cases.

## How It Works

1. **Agents**
   - **Senior Representative**: Analyzes utilization data and creates a helpful, friendly report.
   - **Manual Tester**: Generates comprehensive test cases covering all response codes for authentication services.

2. **Tasks**
   - `inquiry`: Assigned to the Senior Representative. Reads YAML data (`anu.yaml`) and writes `utilisation_reports.md`.
   - `inquiry1`: Assigned to the Manual Tester. Generates authentication test cases and writes `utilisation_re.md`.

3. **Crew Setup & Execution**
   - Agents and tasks are bundled into a `Crew` object.
   - `crewa.kickoff(inputs=input_1)` triggers the execution by providing:
     - `"inq"`: instructions for analysis and test generation.
     - `"yaml_dat_1"`: the loaded YAML content.

4. **Output**
   - `utilisation_reports.md`: Contains a friendly, thorough analysis of the utilization data.
   - `utilisation_re.md`: Contains detailed authentication test cases covering all relevant response codes.
   - Using `full_output=True`, results are also available programmatically via the `kickoff()` return value.

Analyze utilization data from a YAML file.
- Generate detailed utilization reports (`utilisation_reports.md`).
- Create comprehensive test case documents for authentication services (`utilisation_re.md`).

All agents use a local Ollama model (`llama3.2:latest`) served via HTTP.




