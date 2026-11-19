# Group 23 - Project Scope and Overview

Keshav Maharaj (PDF report generation) - 816044435

Gabriel Kanhai (BlueJ Communication) - 816044593

Jonathan Brown (JSON report generation) - 816044103

## Goal

This project implements a Java BlueJ extension for recording, formatting,
analysing and reporting telemetry generated during an Object-Oriented
Programming session. The plugin is packaged as a Maven project and uses the
BlueJ extension API.

## Scope of the implemented solution

The solution records:

- compile starts and compile finishes;
- successful and failed compilations;
- BlueJ-provided compiler messages and line numbers;
- completed method invocations;
- normal invocation exits and exception exits;
- class deletion and class rename callbacks;
- inferred class creation after the first successful compile;
- compile-based edit activity proxies;
- idle periods derived from long gaps or editor inactivity;
- Java editor text-length changes, without storing source text or keystrokes.

At session termination, the plugin:

1. writes raw telemetry to `.telemetry/telemetry_<session-id>.json`;
2. calculates report metrics from that session data;
3. writes an analysis JSON report to `json_reports/report_<session-id>.json`;
4. writes a PDF report to `pdf_reports/report_<session-id>.pdf`.

The JSON report contains session metadata and calculated totals. The PDF
contains compile, error, active/idle and class-timeline summaries.

## Scope boundaries

The project is deliberately limited to information available through:

- the BlueJ public extension callbacks;
- editor text-length sampling where BlueJ exposes an open Java editor;
- the source project directory and session timestamps.

The implementation does not attempt to bypass BlueJ or hook operating-system
keyboard and debugger APIs. This keeps the plugin in the public BlueJ extension
model and avoids storing source code or private editor state.

## Project overview requirements

| Overview requirement | Implementation |
| --- | --- |
| Java implementation | Java extension source and JUnit 5 tests |
| BlueJ integration | `BlueJApiAdapter` and `BlueJEditorActivityTracker` |
| More than one design pattern | Factory, Adapter, Strategy, Listener/Observer-style callbacks, Builder-style aggregation |
| SOLID principles | Interfaces, focused listeners, aggregators and export implementations |
| JUnit test suite | Unit and integration-style callback tests without a GUI |
| Maven packaging | Maven dependencies, compiler, Surefire and shaded JAR packaging |
| JSON export | Raw telemetry JSON and calculated analysis JSON |
| PDF reporting | OpenPDF and JFreeChart report output |

## Intended team workflow

The plugin starts with BlueJ, registers listeners, polls visible editors,
collects events in memory, and exports reports only when the BlueJ extension
terminates. This is a simple batch-report workflow rather than an always-open
network service or database-backed application.

