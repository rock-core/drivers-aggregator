rock_library(aggregator
    SOURCES TimestampEstimator.cpp
            StreamAlignerStatus.cpp
    DEPS_PKGCONFIG base-types base-lib
    # the public headers include (header-only) Boost
    DEPS_CMAKE Boost
    HEADERS TimestampEstimator.hpp
            TimestampEstimatorStatus.hpp
            StreamAligner.hpp
            PullStreamAligner.hpp
            StreamAlignerStatus.hpp
            DetermineSampleTimestamp.hpp)
