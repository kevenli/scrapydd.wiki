
@startuml

package agent{
	TaskExecutor --> CommandRunner
}

package server{
	AddVersionHandler --> CommandRunner
	UploadProject --> CommandRunner
}

VenvRunner *-- ProjectWorkspace

ProjectWorkspace ..> runner

class ProjectWorkspace{
    _f_output
    _workdir
	init()
	find_project_requirements()
	install_requirements()
	pip_install()
	spider_list()
	run_spider()
	find_project_settings()
	put_egg()
	kill_process()
}


class runner{
	command
}

DockerRunner ..> runner : start docker container

VenvRunner o-- IOLoop
DockerRunner o-- IOLoop

VenvRunner --|> CommandRunner 
DockerRunner --|> CommandRunner
CommandRunner o-- SpiderSetting

interface CommandRunner{
	constructor(eggf, workdir=None)
	list() : Future<list>
	crawl(spider_settings) : Future<CrawlResult>
	settings_module() : Future<str>
	kill()
	clear()
}

class VenvRunner
{
	- prepare()
}


package scrapy{
	execute <-- runner
	Settings <-- runner
}

package runner{
	class runner
}
@enduml

![](runner.png)