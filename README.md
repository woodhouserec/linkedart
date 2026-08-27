# Linkedart

Linkedart is a low-volume, read-only Reddit monitoring tool designed to identify recurring product-related problems and user frustrations discussed in public Reddit communities.

## Purpose

The application runs once per day against a predefined, limited list of public subreddits. It retrieves recent public posts from approximately the previous 24 hours and analyzes post titles and bodies to identify:

- product-related complaints;
- usability issues;
- unmet needs;
- recurring user frustrations;
- job-search and LinkedIn-related pain points.

Relevant findings are grouped into aggregated "pain point" categories for private analysis.

## Reddit API usage

Linkedart is designed to use the official Reddit Data API through OAuth.

The application is intentionally read-only. It does **not**:

- create posts or comments;
- vote on content;
- send private messages;
- follow users;
- perform moderation actions;
- attempt to identify Reddit users outside Reddit;
- infer sensitive personal characteristics;
- use Reddit data to train AI or machine-learning models.

## Frequency and scope

- Scheduled frequency: once per day.
- Data window: approximately the previous 24 hours.
- Scope: a predefined list of public subreddits only.
- Expected volume: low.

Initial communities of interest include:

- r/jobs
- r/careerguidance
- r/careeradvice
- r/resumes
- r/recruiting
- r/linkedin
- r/LinkedInLunatics
- r/cscareerquestions
- r/UKJobs
- r/jobsearchhacks

## Processing flow

1. Fetch recent public posts from the configured subreddits.
2. Apply lightweight relevance filtering.
3. Classify posts that describe product or job-search pain points.
4. Group similar findings into aggregated pain-point categories.
5. Store only the information needed for private analysis.

## Status

Early development / API access application stage.

## License

MIT License. See [LICENSE](LICENSE).
