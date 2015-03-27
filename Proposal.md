## Contact information

* Your Name: Sushruth Sivaramakrishnan
* Email Address: sivsushruth@gmail.com
* GitHub Username: [sivsushruth](https://github.com/sivsushruth)
* Twitter Username: [@sivsushruth](https://twitter.com/sivsushruth)
* IRC Nickname: sivsushruth (#ruby, #rubyonrails)
* Webpage/Blog: [sushruth.me](http://sushruth.me)
* College/University: Birla Institute of Technology & Science, Pilani - Goa, India
* Subject/Major: Computer Science

## Project

### Project Name

Web Console Browser Extensions

### Project Description

Rails already has a good web console, but there are a lot of limitations. Creating an browser extension to interact with app can provide various insights and tools to the developer within the browser with ease.

### Why I chose this idea?

I have been doing Ember for a while now and realized that Ember Inspector is one of the best extensions of it's type. I feel that having the power of an extension like Ember Inspector but for Rails is going to be an incredible tool for many developers.

### Outline

I am thinking of taking tips and crucial parts from existing gems like rack-miniprofiler, pry-remote, rails_panel, web-console and hammertime . 

The extension will create a new tab in the developer console just like rails_panel does.

My intention is to provide utility for developers using Rails 4.2 or later.

I have the following ideas in mind, but as I dive deeper into this, I am certain there will be several more good ideas.

1. **Routes details**

2. **Show dev logs in console**

3. **Profile SQL statements generated for the call**

4. **Integrate or build something like https://github.com/guard/guard-livereload , where the page reloads on code change (can be switched on or off via the extention)**

5. **Show deprecation warnings.**

6. **Show the controllers and actions relevant to the request.**

7. **Embed Rails web console within the extension tab.**

### Notes

I intend to break up the entire development in multiple small steps. The first one is interaction of the extension with application itself. 

There is also [rails_panel](https://github.com/dejan/rails_panel), which provides insights to db/rendering/total times, parameter list, rendered views and more. One way forward is to, integrate or expand this gem or grab crucial parts and logic from here.

Rails_panel is a chrome extension that sits on the developer console and shows all the relvent info for each request.

![railspanel](https://cloud.githubusercontent.com/assets/4494/3090049/917e5378-e586-11e3-9bd4-1db232968126.png)

The extension will send an initial request to get the routes details and so on, and will be using good old fashioned polling to get more data as required.

We also have pry-remote and I see a lot of functionality that we need that is present in this gem.

I see this project as an act of gluing together different parts from different gems present.

### Roadmap

These are the first 5 steps that I need to follow.

1) Read thoroughly through all the above stated gems and note down the list of functionalities that we can adopt from them.

2) Start with the either the Chrome or Firefox extension first.

3) Integrate the web-console with the extension.

4) Show logs in the extension(can be toggled).

5) Show routes details and controller and actions relevant to the request.


There needs to be tremendous amounts of research and discussion for each of the steps though. 


## Open Source

### My open source experience

I have been actively helping people on the rails and ruby IRC on freenode and have a dozen merged PRs with rails. I have also developed a couple of gems.

#### Rails

1) [If TZInfo-data is not present in windows, let the user know](https://github.com/rails/rails/pull/19180)

2) [Doc fix (active_support)](https://github.com/rails/rails/pull/19202/files)

3) [Doc fix (active_support)](https://github.com/rails/rails/pull/19205/files)

4) [Doc fix (active_support)](https://github.com/rails/rails/pull/19206/files)

5) [Doc fix (active_support)](https://github.com/rails/rails/pull/19207/files)

6) [Doc fix (active_support)](https://github.com/rails/rails/pull/19209/files)

7) [Doc fix (actionpack)](https://github.com/rails/rails/pull/19210/files)

8) [Doc fix (actionpack)](https://github.com/rails/rails/pull/19212/files)

9) [Doc fix (actionpack)](https://github.com/rails/rails/pull/19214/files)

10) [Doc fix (actionpack)](https://github.com/rails/rails/pull/19218/files)

11) [Doc fix (tools)](https://github.com/rails/rails/pull/19233/files)

12) [Doc fix (active record)](https://github.com/rails/rails/pull/19234/files)

#### Discourse

1) [Doc fix (scripts)](https://github.com/discourse/discourse/pull/3249/files)

#### Oneapi-ruby

1) [Fixes issue where error pops up when sender_address has a whitespace](https://github.com/infobip/oneapi-ruby/pull/6)

#### My Gems

1) [Gemgrapher](https://github.com/sivsushruth/gemgrapher) - CLI tool to generate gem dependency graph from your gemfile.

2) [basE91](https://github.com/sivsushruth/base91) - Gem to encode and decode data using basE91

3) [nexmo-tts](https://github.com/sivsushruth/nexmo-tts) - A Ruby wrapper for the Nexmo API (calls).


## Availability

### Project duration and my availability

This project should take around 6-7 weeks and I have already started with the research work and should get to some concrete discussions in a less than a week.

I intend to devote at least 45 hours a week towards Rails

### Place of stay during GSOC

Mumbai, India

### What timezone will you be working in and what hours do you plan to work? (so we can best match mentors)

To be honest I can adjust with any timezone (current timezone is IST). I have worked with people on other parts of the globe with ease.

### Do you have any commitments for the summer? (holidays/work/summer courses)

I am writing and maintaining a resident management system  for [Seeds of Promise](http://www.seedsofpromise.net/), a non-profit organisation based in Michigan and I need to devote less than a couple of hours each week for it.

## Other

### Previous GSoC experience

None and this is the only GSoC project I am applying for.

### Why did you apply for the Google Summer of Code ?

I have been interacting with the Rails contributors for a decent amount of time now and I have learnt a lot from them, not just directly but, also by following their responses on several issues and other developers PRs. I think GSoC is going to be a platform to further enhance my learning experience.

### Why did you choose Ruby on Rails as a mentoring organization?

I have been working with Ruby and Ruby on Rails for over 1.5 years now and it has helped me in a lot of ways. I am a part of a fast growing startup, managing the entire enterprise solution from end to end and managing 2 developers. Rails has tremendously helped me grow professionally and I think I need to give back something to the opensource community maintaining rails itself. Hence I have been trying to help as many people as possible on the IRC (nick mentioned above). I see GSoC as yet another way I can help Rails grow, but also seek some monetary aid for myself.

### Why me?

I deliver.

I have been reading through the code base for several months now, fixed the documentation in couple of places and have been literally reading through each issue and PR submitted over the last several months. I am pretty familiar with a few parts of Rails, especially ActiveSupport.

I am a tech reviewer for [Rails 4 in Action](http://www.manning.com/bigg2/) by Ryan Bigg, Yehuda Katz, and Steve Klabnik. I am testing the entire book on Windows and I am also trying to write the Rails installation guides for Windows for the book.

I have a blog at [sushruth.me](http://sushruth.me) that has a focus on Rails guys on Windows.

This idea seems definitely most interesting to me, but I am aware a lot of complications will arise. But my experience as a web developer has taught me one thing, no app is impossible and I consider this yet another app I will be working on.
