# KAL.001 | KaLwRij versus B6
[Download the reviewed v1.1 package](./KaLwRij_Reviewed_v1.1.zip) or clone this repository. The ZIP includes the source supplements, scripts, test results, and handoff. The two standalone review files here are copies from the ZIP.

From the cloned repository on Linux run

    echo '2adef97d26dfa65e9fd2fd05ffeb69ded9e1c4b240af12c23b5cfe970adb0c65  KaLwRij_Reviewed_v1.1.zip' | sha256sum -c -
    python -m zipfile -e KaLwRij_Reviewed_v1.1.zip .
    cd KaLwRij
    sha256sum -c REVIEW.sha256

Read START.txt, AGENTS.md, answers.md and README.md. Install the documented dependencies and run bash smoke.sh. Keep the publication queue independent. Use a separate workspace for raw reads. Keep private inventories and unpublished data out of this public repository.

The published tables were rechecked. The Tnfrsf22 joint deletion model is conditional on phase. Sequencing read support and a direct B6 comparison remain pending.

Amend et al. (2015), [PLOS ONE](https://doi.org/10.1371/journal.pone.0127828), CC BY.
