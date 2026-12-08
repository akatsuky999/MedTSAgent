<div align="center">

# MedTSAgent: One-stop Agentic Medical Time Series Management and Analytics

[![Watch on YouTube](https://img.shields.io/badge/%E2%96%B6%20Watch%20Demo%20Video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/_ORLS2Sd2n0)
[![Raw MP4 in Repo](https://img.shields.io/badge/Raw%201080p%20Video-MedTSAgent__ICDE27__DEMO.mp4-0969DA?style=for-the-badge&logo=github&logoColor=white)](./MedTSAgent_ICDE27_DEMO.mp4)

<br>

<a href="https://youtu.be/_ORLS2Sd2n0" target="_blank">
  <img src="assets/video_preview.png" alt="Watch MedTSAgent Demonstration Video on YouTube" width="96%">
</a>

<p>
  <sub><b>▶ Click the preview above to play the demonstration video on YouTube:</b> <a href="https://youtu.be/_ORLS2Sd2n0">https://youtu.be/_ORLS2Sd2n0</a></sub>
</p>

</div>

---

## Abstract

Medical time series (MedTS) are widely maintained in databases as long, multichannel recordings. MedTS research interleaves interactive waveform inspection with numerical computation and querying. However, existing systems support the two separately. They lack a unified data model for the current analysis state, as well as execution and provenance mechanisms that connect screen results, query results, and human review. We present **MedTSAgent**, a one-stop agentic system for MedTS management and analytics. MedTSAgent organizes data and analysis provenance in a hierarchical catalog and represents the researcher's current visualization as a declarative view over the data. The view defines the data range and signal processing settings behind the displayed waveforms, serving as the analysis state shared by the researcher and agent. A unified signal engine evaluates both screen rendering and agent analysis on this view, so that their results agree by construction. The agents mirror the catalog hierarchy: a main agent answers high-level metadata queries, while sub-agents analyze signals with fast MedTS-specific tools. Each finding is stored in the catalog with its evidence view for human review. We demonstrate MedTSAgent on real scalp-EEG data through dataset labeling, view-based question answering, and seizure screening.
