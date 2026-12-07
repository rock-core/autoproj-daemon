# frozen_string_literal: true

source "https://rubygems.org"

group :lint do
    gem "rubocop"
    gem "rubocop-rock"
end

group :vscode do
    gem "debase", ">= 0.2.2.beta10"
    gem "pry"
    gem "pry-byebug"
    gem "ruby-debug-ide", ">= 0.6.0"
    gem "solargraph", ">= 0.38.0"
end

git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

# Specify your gem's dependencies in autoproj-ci.gemspec
gemspec
