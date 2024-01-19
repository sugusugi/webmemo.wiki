Welcome to the webmemo wiki!
# 四角数えるやつ
	input_line = input()

	list_input_length = input_line.split(" ")

	height = int(list_input_length[0])
	weight = int(list_input_length[1])

	input_line = [input() for _ in range(height)]

	list_buff = list("".join(input_line).strip(" ").strip())

	white_count = list_buff.count(".")
	doughnut_count = 0

	for _ in range(white_count):
		white_index = list_buff.index(".")

		list_buff[white_index] = ":"

		if white_index <= weight \
		or white_index % weight == 0 \
		or (white_index + 1) % weight == 0 \
		or white_index >= weight * (height - 1) - 1 \
		or list_buff[white_index - 1] != "#" \
		or list_buff[white_index + 1] != "#":
			continue

		for vector in range(2, 5):
			if list_buff[white_index - ((weight - 3) + vector)] != "#" or list_buff[white_index + ((weight - 3) + vector)] != "#":
				break

		else:
			doughnut_count += 1

	print(doughnut_count)