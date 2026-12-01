# frozen_string_literal: true

require 'colorize'
require 'jekyll'
require 'open3'
require 'json'
require 'date'
require 'rss'
require 'kramdown'

require 'rubocop/rake_task'
task default: :test

RuboCop::RakeTask.new(:rubocop) do |t|
  t.options = ['-D', '-S', '-E']
end

desc 'Build the site with Jekyll'
task :build do
  Jekyll::Commands::Build.process(profile: true)
end

desc 'Remove generated site'
task :clean do
  Jekyll::Commands::Clean.process({})
end

desc 'Check for Jekyll deprecation issues'
task :doctor do
  Jekyll::Commands::Doctor.process({})
end

desc 'Build and validate the site'
task :test do
  notify 'Checking code'
  Rake::Task['rubocop'].invoke
  notify 'Building site'
  Rake::Task['build'].invoke
  notify 'Checking for deprecation issues'
  Rake::Task['doctor'].invoke
end

desc 'Build security advisories table'
task :advisories do
  notify 'Retrieving GitHub advisories via API'

  rss = RSS::Maker.make('2.0') do |feed|
    # Required channel fields
    feed.channel.author = 'Vox Pupuli Security Team'
    feed.channel.updated = Time.now.to_s
    feed.channel.title = 'Vox Pupuli Security Advisories'
    feed.channel.description = 'Feed of all Vox Pupuli and OpenVox Project security advisories.'
    feed.channel.link = 'https://voxpupuli.org/security/'
    feed.channel.categories.new_category do |category|
      category.content = 'Severity'
    end

    File.open('security/index.md', 'a') do |file|
      file.puts
      file.puts '## Security Advisories [<i class="fas fa-rss" aria-hidden="true"></i>](/security/rss.xml)'
      file.puts
      file.puts '| Date | CVE ID | Severity | Scores | |'
      file.puts '|------|--------|----------|--------|-|'

      advisories('openvoxproject', ENV['OPENVOX_ADV_TOKEN']).each do |advisory|
        file.puts md_advisory_row(advisory)
        rss_advisory_row(feed, advisory)
      end

      advisories('voxpupuli', ENV['VOXPUPULI_ADV_TOKEN']).each do |advisory|
        file.puts md_advisory_row(advisory)
        rss_advisory_row(feed, advisory)
      end

      file.puts '{: .table .text-nowrap .table-sm .small}'
    end
  end

  File.write('security/rss.xml', rss.to_s)
end

def advisories(org, token = nil, state = 'published')
  apitoken = token || ENV['GH_TOKEN']
  stdout, stderr, status = Open3.capture3(
    'gh', 'api',
    '-H', 'Accept: application/vnd.github+json',
    '-H', 'X-GitHub-Api-Version: 2022-11-28',
    '-H', "Authorization: Bearer #{apitoken}",
    "/orgs/#{org}/security-advisories?state=#{state}"
  )

  raise "Error retrieving advisories for #{org}: #{stderr}" unless status.success?

  JSON.parse(stdout)
end

def md_advisory_row(advisory)
  date     = Date.parse(advisory['published_at']).strftime('%Y-%m-%d')
  cve      = advisory['cve_id'] || 'CVE-Pending'
  severity = advisory['severity']
  scores   = advisory['cvss_severities'].values.map { |elem| elem['score'] }.compact.join '/'
  infolink = "[#{advisory['summary']}](#{advisory['html_url']})"

  "| #{date} | #{cve} | #{severity} | #{scores} | #{infolink} |"
end

def rss_advisory_row(feed, advisory)
  feed.items.new_item do |item|
    cve    = advisory['cve_id'] || 'CVE-Pending'
    scores = advisory['cvss_severities'].values.map { |elem| elem['score'] }.compact.join '/'

    item.link        = advisory['html_url']
    item.title       = "#{cve} (#{scores}): #{advisory['summary']}"
    item.description = Kramdown::Document.new(advisory['description']).to_html
    item.updated     = advisory['published_at']

    item.categories.new_category do |category|
      category.content = advisory['severity']
    end
  end
end

def notify(message)
  puts
  puts '###################################################'.blue
  puts "#{message}...".blue
  puts '###################################################'.blue
  puts
end
