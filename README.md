# Polly Text-to-Speech Studio

A small Streamlit application that converts typed text into spoken audio with **Amazon Polly** using Python and Boto3. Users can choose a voice, engine, and output format, listen to the result, and download the generated audio.

## Features

- Text-to-speech using Amazon Polly `SynthesizeSpeech`
- Voice and engine selection
- MP3, OGG Vorbis, and PCM output selection
- In-browser audio playback and download
- AWS credentials loaded through the standard AWS credential chain (no keys stored in source code)

## Architecture

`Browser → Streamlit app → Boto3 → Amazon Polly → Audio stream → Playback/download`

## Requirements

- Python 3.10+
- An AWS account
- AWS CLI configured locally, or another supported AWS credential provider
- IAM permission to call `polly:SynthesizeSpeech`

## Setup on Windows

```powershell
git clone https://github.com/YOUR-USERNAME/AWS-Polly-Text-to-Speech.git
cd AWS-Polly-Text-to-Speech

py -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
aws configure
streamlit run app.py
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal and activate again.

For AWS CLI setup, use an IAM identity with only the permissions required for this app. Do not use root-account access keys. Never commit `.aws/credentials`, `.env`, or access keys.

## IAM policy

For this app's basic speech synthesis operation, attach a least-privilege policy like the following to the IAM role/user used by your local AWS profile. Replace `REGION` and `ACCOUNT_ID` if you scope the resource further; Polly resource-level support varies by action, so `Resource: "*"` is used for this action.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SynthesizeSpeech",
      "Effect": "Allow",
      "Action": "polly:SynthesizeSpeech",
      "Resource": "*"
    }
  ]
}
```

If you later add voice discovery, also allow `polly:DescribeVoices`.

## Practical documentation

See [`documentation/Polly_Practical.md`](documentation/Polly_Practical.md).

## Example input

See [`examples/sample_text.txt`](examples/sample_text.txt).

## Cost and cleanup

Amazon Polly usage may incur charges based on the voice/engine and number of characters synthesized. Check current AWS pricing and your account's Free Tier eligibility before testing. This app creates no persistent AWS resources. Stop Streamlit with `Ctrl+C` when finished.

## References

- [Amazon Polly getting started](https://docs.aws.amazon.com/polly/latest/dg/getting-started.html)
- [Synthesize speech example](https://docs.aws.amazon.com/polly/latest/dg/synthesize-example.html)
- [Boto3 Polly reference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/polly.html)
