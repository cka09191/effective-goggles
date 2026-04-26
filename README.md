README.md

## Directory structure(not yet implemented)

lib/VoteAnalyze/
    Analysis/
        VoteMatrix.pm    # build + preprocess
        PCA.pm           # msvd via PDL::LinearAlgebra
        KMeans.pm        # PDL::Stats::Kmeans wrapper
        Classifier.pm    # classify_statements
        Pipeline.pm      # orchestrator
    DB/
        Row/             # Teng row classes (per-table)
            VotingTopic.pm
            VotingStatement.pm
            VotingVote.pm
            VotingAnalysis.pm
        Row.pm           # base (already exists)
        Schema.pm        # add voting_* tables

% amon2-setup.pl --flavor=Teng,Large VoteAnalyze


## Setup
You need to install the dependencies by:

    > carton install

Setup the SQLite3 database:

    > sqlite3 db/development.db < sql/sqlite.sql

And then, run your application server:

    > carton exec perl -Ilib script/voteanalyze-web-server

You can run the admin sites by following:

    > carton exec perl -Ilib script/voteanalyze-admin-server