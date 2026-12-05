🛡️ Layered Defense Blueprint (hybrid cloud)
A defense-in-depth security blueprint for a simulated enterprise with an on-premises data center and a cloud VPC. 🌐 It defines trust zones (DMZ, internal subnets, cloud VPC) and 🔥 firewall rules for each boundary, using stateful inspection and application-layer filtering. It also covers 🚨 IDS/IPS sensor placement, 🦠 malware defense (EDR, email filtering, sandboxing for zero-day threats) and 📊 a risk assessment of 8 threats. The topology diagram is included as an editable draw.io file.

📧 Secure Email Authentication Gateway
Protects a domain from email spoofing and phishing using SPF, DKIM and DMARC. 🔑 Includes the DNS records, a DKIM key pair for signing test emails, and a DMARC policy rolled out from monitor mode to enforcement. 🔍 A web tool or CLI script parses raw email headers and shows a clear SPF/DKIM/DMARC pass/fail summary.

📈 HMM Anomaly Detector
An anomaly detection system for sensor data built with Hidden Markov Models. 🤖 A Gaussian-emission HMM (hmmlearn) is trained on normal behavior, with a log-likelihood threshold derived from the training data. ⏱️ A sliding window scores incoming readings in real time, and 🚩 anomalies are plotted over the raw data. The choice of hidden states is documented.

🔮 Customer Churn Prediction Pipeline
An end-to-end machine learning pipeline that predicts which customers are likely to leave. 🧹 Covers data cleaning, one-hot encoding and engineered features, then 🏆 compares multiple models (logistic regression, random forest) with cross-validation. 📊 Evaluated with AUC-ROC and precision-recall curves, and the best model is served through a ⚡ FastAPI endpoint that returns the churn probability and a prediction.
