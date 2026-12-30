# frozen_string_literal: true

source "https://rubygems.org"

ruby "~> 4.1.0" # Synced from MikeMcQuaid/.github

gem "jekyll"
gem "webrick"

# Liquid and Jekyll require these but omit them from their gemspecs.
gem "bigdecimal"
gem "logger"

# Use the Ruby 4.1 fix from eventmachine/eventmachine#1027 until it is released.
gem "eventmachine", github: "eventmachine/eventmachine", ref: "79f05e4c2853167c4f70fe39c1a9555ff04cf5f1"
