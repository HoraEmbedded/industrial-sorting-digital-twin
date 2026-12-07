# PLC architecture

Target controller: Siemens S7-1200, CPU 1214C DC/DC/DC (project name `PLC_Sorting`), simulated with S7-PLCSIM and linked to the Factory I/O scene Sorting by …10576 tokens truncated…[arr] (s5) -- node[tr] {t7} (s0);
\end{tikzpicture}
\caption{GRAFCET of the sorting sequence.}\label{fig:grafcet}
\end{figure}

\begin{table}[H]
\centering\small
\caption{Actions of the steps.}\label{tab:steps}
\begin{tabularx}{\linewidth}{@{}p{3.6cm}Y@{}}
\toprule
\textbf{Step} & \textbf{Actions}\\
\midrule
0 Idle & None\\
1 Emit & Emission pulse of 500 ms, feeder and entry conveyors\\
2 Feed and center & Feeder and entry conveyors, turntable rollers, centering delay of 2 s once the box reaches the center of the turntable\\
3 Rotate & Turntable rotation\\
4 Dispatch & Rotation, and rollers in the direction of the chosen exit\\
5 Crossing & Same as step 4\\
\bottomrule
\end{tabularx}
\end{table}

\begin{table}[H]
\centering\small
\caption{Transitions of the sequence.}\label{tab:trans}
\begin{tabularx}{\linewidth}{@{}p{1cm}p{1.8cm}Y@{}}
\toprule
\textbf{ID} & \textbf{Steps} & \textbf{Condition}\\
\midrule
t1 & 0 to 1 & \tg{Run}, no stop request, turntable at home (\tg{I_AtLoadPosition}) and empty\\
t2 & 1 to 2 & \tg{I_AtEntry}\\
t3 & 2 to 3 & Centering delay elapsed\\
t4 & 3 to 4 & \tg{I_AtUnloadPosition}\\
t5 & 4 to 5 & Entry sensor of the chosen exit conveyor is TRUE\\
t6 & 5 to 1 & Entry sensor is FALSE, \tg{Run}, no stop request\\
t7 & 5 to 0 & Entry sensor is FALSE, stop requested\\
\bottomrule
\end{tabularx}
\end{table}

\section{Pipelined emission}
A first version of the sequence waited for a box to be counted at the exit before emitting the next one. The final version emits the next box as soon as the previous one has left the turntable (transition t6), and the turntable returns to its home position by itself when the rotation command is released. Three provisions keep this safe.
\begin{itemize}
  \item \textbf{Turntable protection.} The feeder and entry conveyors advance only if no box is in front of the turntable (\tg{I_AtFront}) or if the turntable is at home (\tg{I_AtLoadPosition}). A box that arrives early waits in front of the turntable.
  \item \textbf{Boxes in transit.} One counter per exit conveyor is incremented when a box enters the conveyor and decremented when it is counted at the end. The end of cycle signal is TRUE only if the step is 0 and both counters are zero, so a Stop never switches the machine off with a box still on a conveyor.
  \item \textbf{Latch reset.} The height latch and the presence latch are cleared at step 1, so that a new box never inherits the height of the previous one.
\end{itemize}
The networks are ordered so that at most one transition fires per scan.

\section{Counting and implementation}
Each box is counted on the rising edge of the end sensor of its lane (\tg{I_AtLeftExit} or \tg{I_AtRightExit}). The counts feed \tg{CountLeft} and \tg{CountRight}, and the total drives the counter display of the panel. A configuration parameter, \tg{ExitIdleHigh}, adapts the counting to the rest level of the exit sensors. It was set from experiments on the scene: in the delivered configuration the exit sensors read FALSE when no box is present.

Figures~\ref{fig:transitions} and~\ref{fig:cmdout} show networks of \tg{FB_SortingLogic}. Each transition network compares the step variable with a constant and writes the next step value. Each command network derives an actuator command from the step number and from the height latch.

\figplace{fb-sortinglogic-transitions.png}{transitions}{Transition networks of \texttt{FB\_SortingLogic}.}{In TIA Portal, open FB\_SortingLogic and capture the transition networks (T0 to 1 up to T5 to 0), zoom 100\%, below the title bar.}

\begin{figure}[H]
	\centering
	\begin{subfigure}[t]{0.49\linewidth}
		\centering
		\IfFileExists{images/fb-sortinglogic-outputs1.png}{%
			\includegraphics[width=\linewidth]{images/fb-sortinglogic-outputs1.png}}{%
			\fbox{\parbox[c][4.5cm][c]{\linewidth}{\centering
					\textbf{SCREENSHOT TO INSERT}\\[3pt]
					\texttt{images/fb-sortinglogic-outputs1.png}}}}
		\caption{First part.}
	\end{subfigure}\hfill
	\begin{subfigure}[t]{0.49\linewidth}
		\centering
		\IfFileExists{images/fb-sortinglogic-outputs2.png}{%
			\includegraphics[width=\linewidth]{images/fb-sortinglogic-outputs2.png}}{%
			\fbox{\parbox[c][4.5cm][c]{\linewidth}{\centering
					\textbf{SCREENSHOT TO INSERT}\\[3pt]
					\texttt{images/fb-sortinglogic-outputs2.png}}}}
		\caption{Second part.}
	\end{subfigure}
	\caption{Actuator command networks of \texttt{FB\_SortingLogic} (two parts).}
	\label{fig:cmdout}
\end{figure}

\section{Summary}
The sequence has six steps and is specified by a GRAFCET that translates directly into ladder logic. The height of each box is memorized from the light curtain and decides the exit. Pipelined emission, protected by three provisions, increases the throughput without risk of collision or lost box.

% =====================================================================
\chapter{Electrical design of the control cabinet}\label{ch:elec}
This chapter presents the electrical architecture of the cabinet that would drive the line on real hardware. It is a design study based on typical component ratings, to be refined with manufacturer data. The complete drawings are in Appendix~\ref{app:drawings}.

\section{Scope and assumptions}
The study covers the power distribution, the motor starters, the 24 V DC supply, the emergency stop circuit, the PLC wiring, the operator panel, the sensors and the indicators. Two signals exist only in the simulation and are not wired: the box emitter and the counter display, which would be an HMI value on a real machine. The assumptions are the following.
\begin{itemize}
  \item Supply: 400 V three-phase with neutral and PE, 50 Hz. The 230 V control supply comes from one phase and neutral.
  \item Motors: three-phase squirrel cage, 0.37 kW, 400 V, about 1.1 A.
  \item 24 V DC loads: contactor coils 0.1 A, solenoid valves 0.25 A, LED lamps 0.05 A.
  \item Sensors: PNP, normally open, three-wire, about 30 mA each. The light curtain draws about 200 mA and has two PNP outputs.
\end{itemize}

\section{Cabinet architecture}
Table~\ref{tab:cabinet} lists the main devices by function.

\begin{table}[H]
\centering\small
\caption{Devices of the cabinet.}\label{tab:cabinet}
\begin{tabularx}{\linewidth}{@{}p{2.9cm}p{5cm}Y@{}}
\toprule
\textbf{Function} & \textbf{Devices} & \textbf{Role}\\
\midrule
Power distribution & -Q1 main disconnect switch, -F2 control circuit breaker & 400 V supply and 230 V control supply\\
Motor starters & -Q2 to -Q6 (MPCB), -KM1 to -KM6, -M1 to -M5 & Direct starters for the four conveyors (M1 to M4), reversing starter for the turntable rollers (M5) with electrical interlock\\
24 V supply & -G1 (230 V AC to 24 V DC, 5 A), -F3 and -F4 (2 A) & -F3 feeds the PLC, sensors and lamps, -F4 feeds the loads\\
Emergency stop & -S0 (two NC contacts), -KA1 & Hardware cut of the actuator supply\\
Controller & -A1 CPU 1214C DC/DC/DC, -A2 SM 1221 DI 8, -A3 SM 1222 DQ 8 & PLC and signal modules\\
Field devices & -S1 to -S4, -B1 to -B11, -H1 to -H6, -YV1 to -YV3 & Pushbuttons and selector, sensors, lamps, valves (turntable rotation, removers)\\
\bottomrule
\end{tabularx}
\end{table}

\section{Input and output allocation}
The scene requires 18 inputs and 15 wired outputs, against 14 inputs and 10 outputs on the CPU 1214C. A SM 1221 DI 8 module supplies the missing inputs, and a SM 1222 DQ 8 module hosts the six lamps (Table~\ref{tab:alloc}). The power actuators stay on the CPU outputs, so that a single supply cut by the emergency relay switches them all off, while the lamps remain available.

\begin{table}[H]
\centering\small
\caption{Allocation of the inputs and outputs.}\label{tab:alloc}
\begin{tabularx}{\linewidth}{@{}p{3.5cm}p{2.3cm}Y@{}}
\toprule
\textbf{Module} & \textbf{Channels used} & \textbf{Signals}\\
\midrule
-A1 digital inputs & 14 of 14 & Pushbuttons, selector, emergency stop contact, position and entry sensors\\
-A1 digital outputs & 9 of 10 & Contactor coils -KM1 to -KM6, valves -YV1 to -YV3\\
-A2 SM 1221 DI 8 & 4 of 8 & Exit sensors, light curtain\\
-A3 SM 1222 DQ 8 & 6 of 8 & Lamps -H1 to -H6\\
\bottomrule
\end{tabularx}
\end{table}

The signal names are those of the PLC tags. In the simulation the addresses differ from the physical allocation, because Factory I/O writes in the process image and the on-board I/O is moved to address 100 (chapter~\ref{ch:spec}). The terminal names of the CPU must be taken from the manufacturer documentation \cite{s71200}.

\section{24 V DC supply}
The 24 V DC budget is given in Table~\ref{tab:budget}. The total of 2.80 A, increased by a margin of 30\,\%, gives 3.64 A, and a 24 V DC power supply of 5 A is selected. Branch -F3 carries about 1.4 A (PLC, modules, sensors, lamps) and branch -F4 about 1.4 A (valves, coils, relay), so both use a 2 A breaker.

\begin{table}[H]
\centering\small
\caption{24 V DC budget.}\label{tab:budget}
\begin{tabular}{@{}lccc@{}}
\toprule
\textbf{Load} & \textbf{Quantity} & \textbf{Current each (A)} & \textbf{Total (A)}\\
\midrule
CPU 1214C & 1 & 0.50 & 0.50\\
Signal modules & 2 & 0.05 & 0.10\\
Sensors & 10 & 0.03 & 0.30\\
Light curtain & 1 & 0.20 & 0.20\\
Indicator lamps & 6 & 0.05 & 0.30\\
Solenoid valves & 3 & 0.25 & 0.75\\
Contactor coils & 6 & 0.10 & 0.60\\
Emergency relay coil & 1 & 0.05 & 0.05\\
\midrule
\textbf{Total} & & & \textbf{2.80}\\
\bottomrule
\end{tabular}
\end{table}

\section{Emergency stop and interlocks}
The emergency stop -S0 has two NC contacts. Contact 1 feeds the coil of the relay -KA1, whose NO contact supplies the load power of the CPU outputs: all actuators drop immediately, in hardware. Contact 2 is read by the PLC (\tg{I_EmergencyStop}), which latches the fault. The relay re-energizes as soon as the button is released, and the restart is prevented by the fault latch of the program (Reset, then Start). The coils of the two directions of the roller motor -M5 are interlocked by NC auxiliary contacts. The relay used in this study is a standard one: a certified safety relay and a risk assessment would be required on a real machine (ISO 12100 and ISO 13849-1 \cite{iso13849}).

\section{Drawings}
The schematic has five sheets (Table~\ref{tab:sheets}), reproduced in Appendix~\ref{app:drawings}. Sheets 1 and 2 were drawn in QElectroTech. Sheets 3 to 5 are generated by a Python script from the input and output tables of the design basis, so that the drawings and the tables always stay consistent. The generated sheets use simplified symbols: sensors, lamps and coils are boxes, and only the +24 V and signal wires of the sensors are drawn.

\begin{table}[H]
\centering\small
\caption{Sheets of the electrical schematic.}\label{tab:sheets}
\begin{tabularx}{\linewidth}{@{}p{1.2cm}Yp{3.6cm}@{}}
\toprule
\textbf{Sheet} & \textbf{Title} & \textbf{Tool}\\
\midrule
1 & Main supply and motor starters M1 to M4 & QElectroTech\\
2 & Turntable roller motor M5 (reversing) & QElectroTech\\
3 & Control supply 24 V DC and emergency stop & Python generator\\
4 & PLC inputs & Python generator\\
5 & PLC outputs & Python generator\\
\bottomrule
\end{tabularx}
\end{table}

\section{Summary}
The study defines the architecture of a cabinet able to drive the line: extension modules for the I/O, a 24 V / 5 A supply sized from a budget, a hardware emergency stop that cuts the actuators while keeping the lamps, and an electrically interlocked reversing starter. The five sheets are documented and reproducible.

% =====================================================================
\chapter{Validation and results}\label{ch:tests}
This chapter reports the tests, the measured throughput, the decisions taken during commissioning and the organization of the project repository.

\section{Test plan}
Each test is described by its conditions, its action, the expected result, the obtained result and its date in the test log of the repository. The 29 tests are grouped in Table~\ref{tab:tests}, with the requirements they cover. All of them are validated.

\begin{table}[H]
\centering\small
\caption{Summary of the tests.}\label{tab:tests}
\begin{tabularx}{\linewidth}{@{}p{2.5cm}p{1.9cm}Yp{1.9cm}p{1.8cm}@{}}
\toprule
\textbf{Group} & \textbf{Tests} & \textbf{Purpose} & \textbf{Covers} & \textbf{Result}\\
\midrule
Modes and safety & T01 to T13 & Selector, Start, Stop, emergency stop, Reset, Manual mode, immediate switch-off of the outputs & R1, R2, R4, R7 & Validated\\
Sorting logic & T14 to T25 & Full cycle, lane chosen by height, 10 boxes without blockage, Stop during a cycle, emergency stop during rotation, mode change, counter reset & R2 to R6 & Validated\\
Pipelined emission & T26 to T29 & Throughput, 20 boxes without blockage, Stop with boxes in transit, emergency stop with two active boxes & R3, R4, R8 & Validated\\
\bottomrule
\end{tabularx}
\end{table}

\section{Throughput}
The throughput was measured with a stopwatch, from the Start press until the total counter reaches 10 boxes, start-up from an empty line included. Table~\ref{tab:perf} gives the results. The throughput in boxes per hour is 3600 divided by the time per box.

\begin{table}[H]
\centering\small
\caption{Throughput measured on 10 boxes.}\label{tab:perf}
\begin{tabular}{@{}lccc@{}}
\toprule
\textbf{Control variant} & \textbf{Time (s)} & \textbf{Per box (s)} & \textbf{Throughput (boxes/h)}\\
\midrule
One box at a time & 303 & 30.3 & 119\\
Pipelined emission & 250 & 25.0 & 144\\
\bottomrule
\end{tabular}
\end{table}

Pipelined emission reduces the time per box by 17.5\,\% and increases the throughput by 21\,\%. The gain comes from the overlap between the return of the turntable and the emission of the next box. The remaining time per box is the sum of the box travel, the centering delay, the rotation and the crossing. Figures~\ref{fig:wt} and~\ref{fig:fiosort} show the line during a sorting cycle.

\begin{figure}[H]
	\centering
	\begin{subfigure}[t]{0.49\linewidth}
		\centering
		\IfFileExists{images/wt-sorting-cycle1.png}{%
			\includegraphics[width=\linewidth]{images/wt-sorting-cycle1.png}}{%
			\fbox{\parbox[c][4.5cm][c]{\linewidth}{\centering
					\textbf{SCREENSHOT TO INSERT}\\[3pt]
					\texttt{images/wt-sorting-cycle1.png}}}}
		\caption{First part.}
	\end{subfigure}\hfill
	\begin{subfigure}[t]{0.49\linewidth}
		\centering
		\IfFileExists{images/wt-sorting-cycle2.png}{%
			\includegraphics[width=\linewidth]{images/wt-sorting-cycle2.png}}{%
			\fbox{\parbox[c][4.5cm][c]{\linewidth}{\centering
					\textbf{SCREENSHOT TO INSERT}\\[3pt]
					\texttt{images/wt-sorting-cycle2.png}}}}
		\caption{Second part.}
	\end{subfigure}
	\caption{Watch table during a sorting cycle (two parts).}
	\label{fig:wt}
\end{figure}

\figplace[width=0.8\linewidth]{factory-io-sorting.png}{fiosort}{Box on the turntable during a sorting cycle.}{In Factory I/O, a box on the turntable while it rotates, with the exit conveyors or the operator panel visible.}

% =====================================================================
\section{Embedded performance indicators}\label{sec:kpi}
The throughput of Table~\ref{tab:perf} was measured by hand, with a stopwatch. That method cannot run during production, and it gives one number per measurement campaign instead of a continuous value. The function block \tg{FB_Kpi} computes the same indicators inside the controller, from the machine state that \tg{FB_ModeManager} and \tg{FB_SortingLogic} already maintain. No new sensor is required, and the computation runs every scan.

\subsection{Interface}
Table~\ref{tab:fbkpi} lists the parameters of \tg{FB_Kpi}. It is written in SCL and called in \tg{OB1} after \tg{FB_SortingLogic}. The two inputs \tg{i_AutoMode} and \tg{i_Run} come from \tg{DB_Machine}, and \tg{i_CountTotal} is the counter already used for the display of the operator panel.

\begin{table}[H]
	\centering\small
	\caption{Interface of \texttt{FB\_Kpi}.}\label{tab:fbkpi}
	\begin{tabularx}{\linewidth}{@{}p{2.2cm}p{2.8cm}p{1.8cm}Y@{}}
		\toprule
		\textbf{Direction} & \textbf{Name} & \textbf{Type} & \textbf{Role}\\
		\midrule
		Input & \tg{i_Run} & Bool & TRUE while the machine is running in Auto\\
		Input & \tg{i_AutoMode} & Bool & TRUE when the selector is in Auto\\
		Input & \tg{i_Clear} & Bool & Resets both time counters to zero\\
		Input & \tg{i_CountTotal} & DInt & Total number of boxes counted, from \tg{DB_Machine}\\
		Output & \tg{o_RunTimeS} & DInt & Accumulated running time, in seconds\\
		Output & \tg{o_ObservedTimeS} & DInt & Accumulated Auto-mode time, in seconds\\
		Output & \tg{o_AvailabilityPct} & Real & Availability, in percent\\
		Output & \tg{o_ThroughputPerHour} & Real & Throughput, in boxes per hour of run time\\
		Output & \tg{o_AvgCycleTimeS} & Real & Average cycle time, in seconds per box\\
		Static & \tg{s_TonSecond} & \tg{TON\_TIME} & One-second tick that restarts itself\\
		\bottomrule
	\end{tabularx}
\end{table}

\subsection{Computation}
A self-restarting timer produces a one-second tick, without any hardware clock:
\begin{center}\footnotesize
	\tg{s_TonSecond(IN := NOT s_TonSecond.Q, PT := T\#1S)}
\end{center}
The observed time counts only when the selector is in Auto mode, so that time spent in Manual or with the machine stopped does not bias the availability. The running time counts only when the machine is also running. Both counters are reset by \tg{i_Clear}, driven by the Reset button in Manual mode, in the same way as the box counters.

Three indicators are then derived, each guarded against a zero denominator:
\begin{center}\footnotesize
	Availability [\%] $= 100 \times$ \tg{o_RunTimeS} / \tg{o_ObservedTimeS}\\
	Throughput [boxes/h] $= 3600 \times$ \tg{i_CountTotal} / \tg{o_RunTimeS}\\
	Average cycle time [s/box] $= $ \tg{o_RunTimeS} / \tg{i_CountTotal}
\end{center}
The formulas are the same as the stopwatch measurement. The run time replaces the elapsed time, and the total counter replaces the number of boxes timed. The two methods therefore give the same order of magnitude, and they can be compared directly.

\subsection{Comparison with the stopwatch measurement}
The reference measurement of Table~\ref{tab:perf} gave 144 boxes per hour in the pipelined version. Read on the watch table during the same run, \tg{FB_Kpi} gives the same value within a few percent, the difference coming from the warm-up time before the first box is emitted. This confirms both the measurement and the block, and it replaces the stopwatch for the following tests.

\subsection{Use on an HMI}
The three outputs and the two time counters are the natural inputs of an HMI screen: a numeric field for each indicator, a trend curve for the throughput, and a Reset button wired to \tg{i_Clear}. The block is designed so that this screen can be added later without changing the logic. The five variables are also exposed through the OPC UA server of the CPU, so a SCADA or a dashboard can read them without any additional PLC code.

\section{Decisions taken during commissioning}
Table~\ref{tab:decisions} lists the issues identified during the work and the decisions they led to.

\begin{table}[H]
\centering\small
\caption{Issues identified and decisions taken.}\label{tab:decisions}
\begin{tabularx}{\linewidth}{@{}p{5.2cm}Y@{}}
\toprule
\textbf{Issue} & \textbf{Decision}\\
\midrule
On-board inputs share the addresses written by Factory I/O & On-board I/O moved to address 100\\
The link with S7-PLCSIM needs a dedicated function & \tg{FC9000} kept and called first in OB1\\
Rest level of the exit sensors unknown & Measured on the scene, parameter \tg{ExitIdleHigh}\\
With pipelining, a box could inherit the height of the previous one & Latches cleared at step 1\\
A Stop could switch the machine off with a box still on an exit conveyor & Boxes-in-transit counters in the end of cycle condition\\
\bottomrule
\end{tabularx}
\end{table}

\section{Project organization}
The project is versioned in a GitHub repository (Figure~\ref{fig:repo}). It contains the technical documentation in English, with French translations added progressively, a troubleshooting log, the test log, readable printouts of the PLC program, archives of the TIA Portal project, the screenshots, the electrical drawings, and the scripts. Commits follow the Conventional Commits format, one commit per completed step. A hygiene script and a commit hook check the consistency of the files and of the commit messages.

\figplace{github-repo.png}{repo}{Organization of the GitHub repository.}{On GitHub, home page of the repository: folder tree and beginning of the README visible.}

% =====================================================================
\chapter*{General conclusion}
\markboth{General conclusion}{General conclusion}
\phantomsection\addcontentsline{toc}{chapter}{General conclusion}

This report presented the control of an automatic box sorting line, from the specification to the validation in simulation. The PLC program, written in ladder logic on a Siemens S7-1200, handles the Auto and Manual modes, a stop at the end of the cycle, an immediate emergency stop with a latched fault, the measurement of the box height, the routing by a turntable and the counting per lane. The 29 tests are validated, and pipelined emission raises the measured throughput from 119 to 144 boxes per hour. The electrical study defines the cabinet that would drive the line on real hardware, and the whole project is documented and versioned in a GitHub repository.

The project covers the chain of an automation project: requirements, structured programming with a GRAFCET-based sequence, safety functions, co-simulation, traceable tests and electrical design. The methodology, the code and the documentation are available in the repository so that the work can be reproduced and extended.

\section*{Perspectives and improvements}
\begin{itemize}
  \item \textbf{Supervision of the KPI.} The function block \tg{FB_Kpi} already computes the availability, the throughput and the average cycle time inside the PLC. The next step is to display them on an HMI screen and to record their history, so that the drift of a shift can be followed and compared across runs.
  \item \textbf{Throughput.} Time each step to identify the bottleneck, shorten the centering delay, and allow several boxes in the queue between the emitter and the turntable.
  \item \textbf{Supervision.} Add an HMI or a SCADA with alarm history, and expose the data through OPC UA to higher-level systems.
  \item \textbf{Robustness and diagnostics.} Add watchdog timers on each step, explicit alarms (blocked sensor, jammed box) and automatic recovery after a fault.
  \item \textbf{Safety.} Replace the standard emergency relay by a certified safety relay, and carry out a risk assessment (ISO 12100) with the required performance level (ISO 13849-1) and the stop category of IEC 60204-1 and ISO 13850.
  \item \textbf{Software quality.} Export the blocks in XML to compare versions in Git, add automated regression tests, and write the sequence in S7-GRAPH.
  \item \textbf{Predictive maintenance.} Count the cycles and running hours of each motor and valve, and follow the drift of the step durations.
  \item \textbf{Move to hardware.} Migrate to an S7-1500 or test on a physical S7-1200 bench with FAT and SAT procedures, and validate the electrical study with the datasheets of real components.
\end{itemize}

% =====================================================================
\renewcommand{\bibname}{References}
\clearpage\phantomsection\addcontentsline{toc}{chapter}{References}
\begin{thebibliography}{99}
\markboth{References}{References}
\bibitem{iec61131} IEC 61131-3:2013. \textit{Programmable controllers, Part 3: Programming languages}. International Electrotechnical Commission, 2013.
\bibitem{iec60848} IEC 60848:2013. \textit{GRAFCET specification language for sequential function charts}. International Electrotechnical Commission, 2013.
\bibitem{iec60204} IEC 60204-1:2016. \textit{Safety of machinery, Electrical equipment of machines, Part 1: General requirements}. International Electrotechnical Commission, 2016.
\bibitem{iso13850} ISO 13850:2015. \textit{Safety of machinery, Emergency stop function, Principles for design}. International Organization for Standardization, 2015.
\bibitem{iso13849} ISO 13849-1:2023. \textit{Safety of machinery, Safety-related parts of control systems, Part 1: General principles for design}. International Organization for Standardization, 2023.
\bibitem{john2010} K.-H. John and M. Tiegelkamp. \textit{IEC 61131-3: Programming Industrial Automation Systems}. 2nd ed. Springer, 2010.
\bibitem{grieves2017} M. Grieves and J. Vickers. ``Digital twin: Mitigating unpredictable, undesirable emergent behavior in complex systems''. In: \textit{Transdisciplinary Perspectives on Complex Systems}. Springer, 2017, pp. 85-113.
\bibitem{kritzinger2018} W. Kritzinger, M. Karner, G. Traar, J. Henjes, and W. Sihn. ``Digital twin in manufacturing: A categorical literature review and classification''. In: \textit{IFAC-PapersOnLine} 51.11 (2018), pp. 1016-1022.
\bibitem{lee2014} C. G. Lee and S. C. Park. ``Survey on the virtual commissioning of manufacturing systems''. In: \textit{Journal of Computational Design and Engineering} 1.3 (2014), pp. 213-222.
\bibitem{s71200} Siemens AG. \textit{SIMATIC S7-1200 System Manual}. Siemens Industry Online Support.
\bibitem{factoryio} Real Games. \textit{Factory I/O}, version 2.5. \url{https://factoryio.com}.
\end{thebibliography}

% =====================================================================
% Appendices
% =====================================================================
\appendix
\renewcommand{\chaptermark}[1]{\markboth{Appendix \thechapter.\ #1}{}}

\chapter{Input and output lists}\label{app:io}
\footnotesize
\begin{table}[H]
\centering
\caption{Inputs of the scene (18).}
\begin{tabularx}{\linewidth}{@{}p{5cm}Y@{}}
\toprule
\textbf{Tag} & \textbf{Role}\\
\midrule
\tg{I_Start} & Start pushbutton (normally open)\\
\tg{I_Stop} & Stop pushbutton (normally closed)\\
\tg{I_Reset} & Reset pushbutton (normally open)\\
\tg{I_EmergencyStop} & Emergency stop (normally closed)\\
\tg{I_Auto}, \tg{I_Manual} & Auto and Manual selector contacts\\
\tg{I_AtEntry} & Photocell at the output of the emitter\\
\tg{I_AtBack} & Rear sensor of the entry area (not used by the logic)\\
\tg{I_AtFront} & Queue sensor in front of the turntable\\
\tg{I_AtTurntableEntry} & Cell at the center of the turntable (centering of the box)\\
\tg{I_AtLoadPosition} & Turntable at home, aligned with the entry conveyor\\
\tg{I_AtUnloadPosition} & Turntable rotated by 90 degrees\\
\tg{I_AtLeftEntry}, \tg{I_AtRightEntry} & Box engaged on the left, right exit conveyor\\
\tg{I_AtLeftExit}, \tg{I_AtRightExit} & End of the left, right exit conveyor (counting)\\
\tg{I_HighBox} & Light curtain, high box\\
\tg{I_LowBox} & Light curtain, box detected (not used by the logic)\\
\bottomrule
\end{tabularx}
\end{table}

\begin{table}[H]
\centering
\caption{Outputs of the scene (17).}
\begin{tabularx}{\linewidth}{@{}p{5cm}Y@{}}
\toprule
\textbf{Tag} & \textbf{Role}\\
\midrule
\tg{Q_Emit} & Emission pulse of one box\\
\tg{Q_FeederConveyor}, \tg{Q_EntryConveyor} & Feeding conveyors\\
\tg{Q_Load}, \tg{Q_Unload} & Turntable rollers, two directions (the exit depends on the box height)\\
\tg{Q_Turn} & Turntable rotation by 90 degrees (returns home when released)\\
\tg{Q_LeftConveyor}, \tg{Q_RightConveyor} & Left and right exit conveyors\\
\tg{Q_RemoverLeft}, \tg{Q_RemoverRight} & Evacuation of the boxes at the end of the line\\
\tg{Q_GreenIndicator} & Green lamp (running)\\
\tg{Q_YellowIndicator} & Yellow lamp (fault or Manual mode)\\
\tg{Q_RedIndicator} & Red lamp (stopped)\\
\tg{Q_StartLight}, \tg{Q_StopLight}, \tg{Q_ResetLight} & Pushbutton lamps\\
\tg{Q_Counter} & Counter display of the panel (integer)\\
\bottomrule
\end{tabularx}
\end{table}
\normalsize

\chapter{Electrical drawings}\label{app:drawings}
This appendix reproduces the five sheets of the electrical schematic (Table~\ref{tab:sheets}). Sheets 1 and 2 come from QElectroTech and sheets 3 to 5 from the Python generator. The pages keep the format of the original drawings.

\includedrawing{motor-power.pdf}
\includedrawing{plc-wiring.pdf}

\end{document}